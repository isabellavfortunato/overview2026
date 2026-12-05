# Panorama 2026 da Isabella Fortunato Traduções

Site com login que mostra o panorama do ano da empresa de tradução. Os números ficam no Firestore e só aparecem para o e-mail autorizado.

| Arquivo | Para que serve |
|---|---|
| site/index.html | A tela (HTML e CSS), sem script na página |
| site/app.js | Login, leitura dos dados no Firestore, cálculos e desenho das abas |
| site/firebase-config.js | Configuração pública do Firebase |
| site/privacidade.html | Política de privacidade (rascunho) |
| site/manifest.json e ícones | Instalação na tela de início |
| firestore.rules | Regras do Firestore, coladas à mão no console |
| netlify.toml | Publicação da pasta site e cabeçalhos de segurança |

| Camada de segurança | Como funciona |
|---|---|
| Dados fora do código | Nenhum número fica nos arquivos do site; tudo vem do Firestore depois do login |
| Login | E-mail e senha do Firebase, sem cadastro aberto |
| Regras do Firestore | Só o e-mail autorizado lê e grava, com lista fechada de conjuntos e campos |
| Chave do Firebase | Pública, restrita ao endereço do site no Google Cloud |
| Cabeçalhos | Content-Security-Policy, HSTS, X-Frame-Options e outros no netlify.toml |
| Repositório | Privado |

Para atualizar os números, entre no site, clique em Atualizar dados e escolha o arquivo .json enviado pelo Claude.
