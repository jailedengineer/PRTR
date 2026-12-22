# Notas de roteadores PRTR/BSDRP: IX.br, LAG e firewall

Truques e armadilhas aprendidos em produção e em laboratório. Cada item diz o problema, a regra
e como conferir. Os MACs, nomes de interface e endereços abaixo são exemplos: os MACs usam a
faixa reservada para documentação (RFC 7042, `00:00:5e:00:53:00` a `00:00:5e:00:53:ff`).

---

## 1. IPv6 e MLD na matriz do IX.br

O IX.br proíbe tráfego IPv6 nas VLANs ATMv4 e trata MLD indevido como violação.

### Regras

- **VLAN ATMv4:** IPv6 totalmente desligado, sem link-local.
- **VLAN ATMv6:** com link-local. Sem ele, o MLD sai com origem `::`, o que também gera notificação.
- **Interfaces que não falam com o IX** (membros de LAG, a própria LAG, VLAN externa de Q-in-Q,
  portas sem uso): IPv6 desligado.

```sh
ifconfig_lagg0_100_ipv6="inet6 -auto_linklocal ifdisabled"
```

### Armadilhas

- **Rajada de MLD no boot.** Atribuir endereço a uma VLAN cria o link-local e emite MLDv2 para
  `ff02::16` em menos de 1 segundo, antes do `ifdisabled` entrar. Quando as VLANs são criadas em
  `rc.local`: envolver a criação com `sysctl net.inet6.ip6.auto_linklocal=0` no início e `=1` no
  fim, mais `inet6 ifdisabled` explícito em cada VLAN ATMv4 e externa.
- **`-auto_linklocal` não apaga o link-local que já existe.** Só impede que novos sejam criados.
  Um link-local que sobra numa interface com `IFDISABLED` fica `tentative`: o DAD nunca roda,
  então ele nunca é usado nem transmitido. Para limpar a saída do `ifconfig`, apagar no
  `rc.local`: `ifconfig lagg0 inet6 fe80::...%lagg0 delete`.
- **PRTR ativa IPv6 em todas as interfaces por padrão.** No FreeBSD puro, interface sem linha
  `ifconfig_*_ipv6` sobe com `IFDISABLED`. Em PRTR não: conferir
  `grep ipv6_activate /etc/defaults/vendor.conf` e desligar explicitamente.
- **Os sysctls de nodeinfo não impedem as adesões a grupo.** `net.inet6.icmp6.nodeinfo=0` e
  `nodeinfo_oldmcprefix=0` só calam o respondedor. `ifmcstat` mostra que os grupos NI da RFC 4620
  continuam sendo aderidos em todas as interfaces IPv6. Manter os sysctls (em `sysctl.conf.local`),
  mas a garantia real é o filtro da seção 4.
- **Algumas matrizes têm querier MLD ativo.** Nesse caso o roteador responde às consultas e o MLD
  é inevitável por configuração; precisa ser filtrado na saída.

### Como conferir

```sh
ifconfig lagg0.100 | grep nd6           # deve mostrar IFDISABLED
ifmcstat -i lagg0.101                   # grupos aderidos na ATMv6
tcpdump -ni lagg0.100 ether src 02:00:5e:00:53:10 and ip6   # ATMv4: zero pacotes
```

### Proposta upstream não aceita: `no_mld` (D59160)

Em agosto de 2026 foi proposta ao FreeBSD uma opção por interface para suprimir o envio de
relatórios MLD: [D59160](https://reviews.freebsd.org/D59160).

- **Como funcionava:** uma nova flag nd6, `ND6_IFF_NO_MLD`, ligada com
  `ifconfig <interface> inet6 no_mld`, no mesmo estilo de `no_dad` e `no_radr`. O bloqueio ficava
  num único ponto, `mld_dispatch_packet()`, por onde passa todo envio de MLD. As adesões a grupo,
  o DAD e o ND continuavam normais; só os relatórios deixavam de sair.
- **Vantagem pretendida:** a flag vale no mesmo `ifconfig` que coloca o endereço, então fecha a
  janela do boot sem depender da ordem entre `netif` e `ipfw`.
- **Por que não foi aceita:** os revisores consideraram que o MLD é parte obrigatória do IPv6 e
  que suprimir tráfego de saída é papel do firewall, não da pilha. Mostraram também que a janela
  do boot se fecha carregando o ipfw no loader com `net.inet.ip.fw.default_to_accept=0`
  (seção 4).
- **Resultado:** a solução adotada é o filtro de saída no ipfw. O patch fica guardado como opção
  privada para PRTR, caso um dia seja útil.

---

## 2. MACs registrados no IX

O IX.br libera a porta por MAC (ACL). Trocar o MAC derruba o tráfego até um novo pedido.

- **Ao trocar o equipamento, manter o MAC antigo** com `ether` na interface: assim não é
  preciso mexer na ACL. Se a conexão de um IX mudar de roteador na mesma porta do IX.br, o MAC
  vai junto.
- **MAC de LAG:** fixo, administrado localmente (IEEE 802c SLAP, quadrante AAI, primeiro octeto
  `0x02`), derivado do MAC de fábrica do primeiro membro. Exemplo: se `ixl0` tem
  `00:00:5e:00:53:10`, `lagg0` usa `02:00:5e:00:53:10`.
  Motivo: o FreeBSD copia o MAC do primeiro membro para a LAG; se esse membro falhar ou a ordem
  mudar, o MAC muda junto e a ACL do IX quebra.
- **O `ether` da LAG não fica se vier na mesma linha dos `laggport`.** O `ifconfig` executa o
  `up` na hora e deixa a troca de endereço para o fim, e a LAG sobe com o MAC do membro.
  Separar criação e configuração:

```sh
create_args_lagg0="laggproto lacp laggport ixl0 laggport ixl1 lagghash l2,l3,l4"
ifconfig_lagg0="ether 02:00:5e:00:53:10 up"
```

- **Membros assumem o MAC da LAG.** `ifconfig ixl0` mostra `ether` (o da LAG) e `hwaddr`
  (o de fábrica). Não usar um ex-membro sozinho com o MAC de fábrica que virou base da LAG.

---

## 3. VLANs, Q-in-Q, LAG e MTU

- **IP MTU no IX é 1500.** A interface onde fica o endereço IP do ATM tem que estar em 1500.
- **Q-in-Q (transporte com porta virtual):** porta física com `mtu 1504`, VLANs aninhadas
  (externa do transporte, internas ATMv4/ATMv6) criadas em `/etc/rc.local`, com
  `net.link.vlan.soft_pad=1`. A VLAN externa leva `inet6 ifdisabled`.
- **802.1Q simples:** VLANs em `rc.conf` com `vlans_<interface>="<v4> <v6>"`.
- **A LAG impõe seu MTU aos membros.** `mtu` nas linhas `ifconfig_ixl*` não vale depois que a
  porta entra na LAG; o MTU vai na linha da LAG. As VLANs herdam o MTU da LAG.
- **LACP:** membros saudáveis mostram `flags=1c<ACTIVE,COLLECTING,DISTRIBUTING>`. Com `flags=0<>`
  o link físico está de pé, mas o LACP não negociou. Ver o parceiro em `ifconfig -v lagg0`:
  parceiro zerado significa que o outro lado não envia LACP.
- **Uma LAG não atravessa IX diferentes.** O LACP termina no transporte, que entrega as VLANs de
  cada IX dentro do feixe.
- **Porta virtual não permite VLAN bilateral (PNI)** com outros participantes. Para ter PNI, é
  preciso conexão direta no IX.

---

## 4. Firewall de borda (`rc.ipfw_borda_simple`)

Repositório: `github.com/jailedengineer/firewall-freebsd`. Ruleset sem estado para roteadores
de borda.

- **Tabelas de interface:** `IXFABRIC` lista todas as VLANs de IX (v4 e v6); `EGP` lista as
  interfaces de upstream/downstream. Evitar tabela de prefixos para antispoof mantida à mão:
  replicada em vários roteadores, gera erros silenciosos quando um fica desatualizado.
- **Filtro de MLD na saída:**
  `deny ipv6-icmp ... icmp6types 130,131,132,143 out via table(IXFABRIC)`.
  O ipfw casa o MLD mesmo através do cabeçalho Hop-by-Hop, e o NS do DAD/ND continua passando
  (testado em laboratório: ping6 ao route server segue funcionando).
- **A ordem importa:** se houver regras liberando todo `ipv6-icmp` de/para `ff02::/16` e
  `fe80::/10`, o deny de MLD precisa vir **antes delas**, ou nunca casa.
- **Regra padrão 65535:** pode ser `allow` ou `deny` conforme o kernel/loader. Um ruleset que
  falha ao carregar deixa uma máquina aberta e a outra isolada. Manter produção e laboratório
  iguais e saber qual é.
- **Janela do boot:** `rcorder` roda `netif` antes de `ipfw`. Com o ipfw carregado pelo
  `rc.conf`, o que as interfaces emitem ao subir escapa do firewall. Fecha-se com
  `ipfw_load="YES"` e `net.inet.ip.fw.default_to_accept=0` no `loader.conf`.
- **Vale contar antes de bloquear.** Uma regra só de contagem para origem RFC1918 saindo para o
  IX revela sessões e clientes com endereçamento privado nos enlaces, antes de qualquer bloqueio.

### Como conferir

```sh
ipfw -a list <número da regra de MLD>   # contador subindo = MLD bloqueado
ipfw -S show | head                      # mostra também regras desativadas (kill switch)
```

---

## 5. NanoBSD (PRTR/BSDRP)

- **`/etc` é tmpfs.** Mudança sem `config save` some no reboot. O `reboot` avisa e pergunta.
- **`/cfg` sobrepõe `/conf/base/etc` no boot.** Um arquivo salvo em `/cfg` vence o da imagem em
  todos os upgrades seguintes. Para voltar a seguir a imagem:

```sh
mount /cfg
rm /cfg/ssl/openssl.cnf
umount /cfg
```

- **`/conf/base/etc`** mostra o `/etc` exatamente como veio da imagem. Bom para conferir o que um
  build gerou, sem a interferência do `/cfg`.
- **Upgrade com `/data` pequeno** (por exemplo em VM de laboratório): baixar para um tmpfs e
  conferir antes de gravar.

```sh
mount -t tmpfs tmpfs /mnt
cd /mnt
fetch https://example.org/releases/PRTR-VERSION-upgrade-amd64.img.xz
fetch https://example.org/releases/PRTR-VERSION-upgrade-amd64.img.xz.sha256
shasum -a 256 -c PRTR-VERSION-upgrade-amd64.img.xz.sha256
xzcat PRTR-VERSION-upgrade-amd64.img.xz | upgrade
reboot
```

- **`/etc/version.build`** registra os commits de FreeBSD e ports de cada imagem.

---

## 6. BGP

- **iBGP com refletor de rotas:** o refletor não troca o next hop. Rotas aprendidas no IX
  chegam aos outros roteadores com next hop dentro da rede do IX, fora do IGP, e são descartadas.
  Usar `next hop self` nas sessões iBGP dos roteadores de borda (BIRD, dentro do canal).
- **Sessões iBGP pelos loopbacks** (`source address`), com os loopbacks no IGP.

---

## Referências

- Documento de práticas do IX.br: `PRT_IX.br_V1.0_30_06_2017.pdf`
- RFC 4620 (grupos Node Information), RFC 4541 (MLD snooping), RFC 7042 (MACs para documentação),
  IEEE 802c (SLAP)
