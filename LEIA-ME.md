# Wallpaper DPOnet: como publicar

Página estática (HTML, CSS e JavaScript puros). Não precisa de banco de dados, backend, build nem instalação de pacotes.

## O que tem na pasta

| Arquivo | O que é |
|---|---|
| `index.html` | A página inteira, com estilo e código |
| `assets/base_<setor>_claro.jpg` / `_escuro.jpg` | 16 fundos (8 setores × versão clara e escura), 1920×1080 |
| `assets/card.png` | Card de boas práticas (obrigatório), com as 6 dicas |
| `assets/polaroid1.png` a `polaroid3.png` | Molduras dos polaroids |
| `assets/notebook.png`, `coffee.png`, `plant.png`, `controller.png` | Elementos opcionais |
| `assets/dashes.png` | Detalhe gráfico (pode ficar, não ocupa espaço relevante) |

Total aproximado: 10 MB.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub e suba o conteúdo desta pasta (`index.html`, `assets/`, `LEIA-ME.md`, `.gitignore`) na raiz.
2. Em **Settings → Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
3. Em 1–2 minutos a página fica em `https://<usuario>.github.io/<repositorio>/`.

## Como publicar em outro servidor

1. Copie a pasta inteira (`index.html` + `assets/`) para qualquer servidor web estático: Apache, Nginx, IIS, intranet, GitHub Pages, Netlify, S3 etc.
2. Mantenha a estrutura: `index.html` e a pasta `assets/` no mesmo nível.
3. Acesse pelo endereço do servidor (ex.: `https://intranet.dponet.com.br/wallpaper/`).

Teste rápido no próprio computador (precisa de Python):

```bash
cd "Wallpaper DPOnet - servidor"
python3 -m http.server 8080
```

Depois abra `http://localhost:8080`.

## Pontos de atenção

- **Precisa ser servido por HTTP/HTTPS.** Abrir o `index.html` com duplo clique (`file://`) faz o navegador bloquear a geração da imagem final.
- **Fonte:** a página carrega a Raleway do Google Fonts. Se a rede da empresa bloquear `fonts.googleapis.com`, o nome sai em outra fonte. Nesse caso, baixe a Raleway Black Italic, coloque em `assets/` e troque o `<link>` do Google Fonts por um `@font-face` local.
- **Privacidade:** as fotos que o colaborador coloca nos polaroids ficam só no navegador dele. Nada é enviado ao servidor.
- **Navegadores:** Chrome, Edge, Firefox e Safari atuais.

## Como atualizar

- **Trocar um fundo:** substitua o JPG em `assets/` mantendo o mesmo nome e o tamanho 1920×1080.
- **Mudar a posição do nome de um setor:** edite o bloco `SECTORS` no `index.html` (`x`, `base` = linha de base do texto, `rot` = rotação em graus).
- **Novo elemento:** adicione um PNG com fundo transparente em `assets/` e uma linha no bloco `ELEMENTS` do `index.html`.

Desenvolvido pelo time de Marketing da DPOnet.
