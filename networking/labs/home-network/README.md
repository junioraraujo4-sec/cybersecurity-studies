# Diagrama da minha rede doméstica

Exercício prático de fundamentos de redes: descobri quais aparelhos estão na minha rede de casa e desenhei como eles se conectam.

![Diagrama da rede da minha casa](rede-casa.svg)

## Por que eu fiz este projeto

Estou estudando redes e segurança do zero, na prática. Para entender como uma rede funciona, eu precisava primeiro enxergar a minha própria rede: quantos aparelhos existem, como se conectam e por onde o tráfego passa. Este é o resultado dessa observação.

## Como eu descobri os aparelhos

1. **`ipconfig /all`** — vi os dados do meu computador: IP, máscara, gateway padrão, DNS e endereço MAC das placas de rede.
2. **`nmap -sn 192.168.0.0/24`** — listei os hosts ativos da rede, com IP e MAC de cada um.
3. **`ping -a`** e **`arp -a`** — tentei ver o nome dos aparelhos.
4. **Análise do MAC** — consultei o prefixo do fabricante e observei MACs aleatórios (aparelhos que escondem o fabricante).
5. **Wireshark** — observei o tráfego do meu computador e mensagens gerais da rede (ARP, mDNS, SSDP, DHCP) para entender o que é possível ver sem invadir a privacidade de ninguém.

## O que cada dispositivo faz

| Dispositivo | O que faz | Camada |
|---|---|---|
| Internet (ISP) | Rede externa, não confiável | — |
| Modem | Recebe o sinal da operadora (fibra/cabo) e entrega a internet ao router | Física |
| Router Wi-Fi | Distribui IPs (DHCP), resolve nomes (DNS), faz o gateway e tem firewall embutido | Rede |
| Access point | Emissor de Wi-Fi, dentro do próprio router | Enlace |
| PC por cabo | Meu computador pela placa Ethernet (mais estável e rápido) | — |
| PC por Wi-Fi | Meu computador pela rede sem fio | — |
| Celulares | Aparelhos da família conectados pelo Wi-Fi | — |
| Outro aparelho | Aparelho visto pelo Nmap que não consegui identificar | — |

## O que eu aprendi sobre segurança

- O **hub** repetia tudo para todas as portas, então qualquer um podia ouvir o tráfego dos outros. O **switch** usa uma tabela MAC ↔ porta e entrega cada pacote só ao dono.
- O **Wi-Fi** funciona parecido com um switch: cada estação recebe só os pacotes dela. Por isso, no Wireshark eu vejo o tráfego do meu PC e mensagens gerais (broadcast, ARP, mDNS), não o conteúdo dos celulares.
- O **router tem firewall embutido**, mas o firewall é só uma das defesas. Na minha rede, o painel do router está protegido por senha.
- O **gateway padrão** é o IP do router. Os aparelhos de casa conversam com o router primeiro; o router decide o que sai para a internet.
- **HTTPS/TLS** protege o conteúdo das conexões. Dá para ver *qual* site foi acessado pelo DNS e pelo handshake, mas não o que a pessoa digitou, a senha ou a mensagem.
- **MAC aleatório**: celulares modernos trocam o endereço MAC para não revelar o fabricante. É um recurso de privacidade.
- **Diagrama de rede**: desenhar a rede ajuda a visualizar a arquitetura e pensar onde ficam os pontos que precisam de proteção.

## Privacidade

Os endereços IP das máquinas, os endereços MAC e os nomes reais dos aparelhos foram trocados por rótulos genéricos. Só a faixa privada de rede (`192.168.0.0/24`) é mencionada, porque ela não identifica ninguém.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `rede-casa.drawio` | Diagrama editável (abra no [draw.io](https://app.diagrams.net) ou no VS Code com a extensão Draw.io) |
| `rede-casa.svg` | Imagem do diagrama usada no README |
| `README.md` | Este arquivo |
