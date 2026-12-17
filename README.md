# vpn-menu

Conecte e desconecte VPNs OpenVPN no Linux por um menu no terminal, navegando com as setas.

- **Menu montado por você:** cadastre cada VPN com um grupo (ex.: `Acme`), um ambiente (`dev`, `hml`, `prod`...) e o arquivo `.ovpn`.
- **Um script só, sem dependências:** é bash puro e funciona chamado de qualquer shell (bash, zsh, fish...).
- **Seletor de arquivo:** encontra os `.ovpn` na sua pasta pessoal ou abre uma janela gráfica (zenity).
- **DNS por VPN:** configura o DNS do túnel pelo systemd-resolved, e só os domínios que você listar passam pela VPN.
- **Banner ao conectar:** mostra o nome da VPN em letras grandes, com a cor do ambiente (🟢 dev, 🟡 hml/qa, 🔴 prod), para você nunca rodar nada em produção achando que está em dev. Se preferir, dá para trocar pelo banner do seu time.

```
  █████╗  ██████╗███╗   ███╗███████╗      ██████╗ ██████╗  ██████╗ ██████╗
 ██╔══██╗██╔════╝████╗ ████║██╔════╝      ██╔══██╗██╔══██╗██╔═══██╗██╔══██╗
 ███████║██║     ██╔████╔██║█████╗  █████╗██████╔╝██████╔╝██║   ██║██║  ██║
 ██╔══██║██║     ██║╚██╔╝██║██╔══╝  ╚════╝██╔═══╝ ██╔══██╗██║   ██║██║  ██║
 ██║  ██║╚██████╗██║ ╚═╝ ██║███████╗      ██║     ██║  ██║╚██████╔╝██████╔╝
 ╚═╝  ╚═╝ ╚═════╝╚═╝     ╚═╝╚══════╝      ╚═╝     ╚═╝  ╚═╝ ╚═════╝ ╚═════╝
  🔴 PRODUÇÃO — cuidado com o que você roda  Acme › prod
```

## Instalação

Testado no Ubuntu. Precisa de bash 4+, `openvpn` e `sudo`.

```bash
sudo apt install openvpn
git clone https://github.com/guicaxero/vpn-menu.git
cd vpn-menu
mkdir -p ~/.local/bin
cp vpn ~/.local/bin/ && chmod +x ~/.local/bin/vpn
```

Se o comando `vpn` não for encontrado, abra um terminal novo. O Ubuntu só coloca `~/.local/bin` no PATH quando essa pasta já existe no login.

## Uso

| Comando | O que faz |
|---|---|
| `vpn cadastrar` | cadastra uma VPN: grupo → ambiente → arquivo `.ovpn` |
| `vpn on [nome\|grupo]` | conecta; sem argumento, abre o menu |
| `vpn off [nome]` | desconecta uma VPN; sem argumento, desconecta todas |
| `vpn list` | lista as VPNs e o status de cada uma |
| `vpn arquivo [nome]` | troca o `.ovpn` de uma VPN (no menu: tecla `e`) |
| `vpn remover [nome]` | tira uma VPN do menu (o `.ovpn` não é apagado) |
| `vpn time [time]` | banner: `fluminense`, `vasco` ou `nenhum` (padrão: nome da VPN) |
| `vpn log <nome>` | acompanha o log da conexão |

No menu: use ↑/↓ (ou `j`/`k`) para navegar, `enter` para escolher, `e` para trocar o `.ovpn` e `esc`/`q` para voltar.

Cada VPN tem um nome no formato `grupo-ambiente`, por exemplo `acme-dev`. Use esse nome para conectar direto: `vpn on acme-dev`.

### Cor do banner por ambiente

| Ambiente | Cor |
|---|---|
| `prod`, `prd`, `producao`, `production` | 🔴 vermelho + aviso |
| `hml`, `qa`, `homolog`, `stage`, `staging`, `uat` | 🟡 amarelo |
| `dev`, `local`, `sandbox` | 🟢 verde |
| qualquer outro | 🔵 azul |

## Configuração

Tudo fica em `~/.config/vpn/`:

- `conexoes.conf`: as VPNs cadastradas. O script mantém esse arquivo; use `vpn cadastrar`, `arquivo` e `remover` em vez de editar.
- `preferencias.conf`: o time do banner, mantido pelo script.
- `vpns.conf` (opcional): DNS e opções extras do `openvpn` por VPN. Veja o [`vpns.conf.exemplo`](vpns.conf.exemplo).

### Atalhos no shell (opcional)

Para ter `vpn-acme-dev` e `vpn-acme-dev-off` como comandos, adicione ao `~/.bashrc` ou ao `~/.zshrc`:

```bash
for _n in $(vpn nomes 2>/dev/null); do
  alias "vpn-$_n"="vpn on $_n"
  alias "vpn-$_n-off"="vpn off $_n"
done
unset _n
```

## Como funciona

O `openvpn` roda como daemon via `sudo`, com pid e log em `/tmp/vpn-<nome>.pid` e `/tmp/vpn-<nome>.log`. O script espera até 30s pela mensagem `Initialization Sequence Completed` e avisa na hora se a autenticação falhar. Depois aplica o DNS configurado com `resolvectl`.
