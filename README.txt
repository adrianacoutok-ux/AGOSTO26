APRESENTAÇÃO — PROJETO AMEA
"A vida mais importante é a sua"
============================================
Versão preparada para publicação em um repositório novo no GitHub,
via GitHub Pages.


CONTEÚDO DESTA PASTA
---------------------
index.html              → arquivo principal, fica na raiz (obrigatório
                           para o GitHub Pages funcionar)
.nojekyll                → arquivo vazio; avisa o GitHub Pages para não
                           processar o site com Jekyll (evita que pastas
                           começadas com "_" ou outros detalhes sejam
                           ignorados por engano)
assets/css/style.css     → toda a estilização visual
assets/js/app.js         → navegação por slides (clique, setas, trilha
                           lateral, contador)
assets/images/           → as 7 imagens usadas na apresentação (logos,
                           símbolo da borboleta e os 4 cards fornecidos
                           prontos pela AMEA)
assets/fonts/            → vazio de propósito — a apresentação usa
                           apenas fontes do sistema, não depende de
                           nenhum arquivo de fonte
assets/icons/            → reservado, não utilizado nesta versão

Todos os caminhos dentro do index.html são relativos (começam com
"assets/", nunca com "/"), então funcionam tanto na raiz de um domínio
quanto em um subcaminho de projeto, como:

    https://seu-usuario.github.io/nome-do-repositorio/

Nada depende de internet, de nenhum serviço externo, do computador
onde foi criado, ou do ambiente do Claude.


COMO PUBLICAR NO GITHUB PAGES
--------------------------------
1. Crie um repositório novo no GitHub (pode ser público ou privado,
   desde que sua conta tenha GitHub Pages disponível para repositórios
   privados — contas gratuitas só publicam Pages de repositórios
   públicos).
2. Envie TODO o conteúdo desta pasta para a raiz do repositório —
   incluindo o arquivo .nojekyll, que é invisible em alguns
   exploradores de arquivo por começar com ponto, mas precisa ir junto.
   Não crie uma subpasta "APRESENTACAO-AMEA" dentro do repositório:
   o index.html deve ficar direto na raiz.
3. No GitHub, vá em Settings → Pages.
4. Em "Source", escolha "Deploy from a branch".
5. Em "Branch", escolha "main" (ou "master") e a pasta "/ (root)".
6. Salve. Em alguns minutos, o GitHub mostra o link do site, no formato:
       https://seu-usuario.github.io/nome-do-repositorio/
7. Esse link já abre a apresentação direto — não precisa configurar
   mais nada.


COMO TESTAR NO SEU COMPUTADOR ANTES DE PUBLICAR
---------------------------------------------------
Basta dar duplo clique em "index.html" — abre no navegador padrão e
funciona exatamente como a versão aprovada.


NAVEGAÇÃO DA APRESENTAÇÃO
----------------------------
• Clique no lado direito da tela → avança
• Clique no lado esquerdo da tela → volta
• Setas do teclado (→ ↓ ou ← ↑), barra de espaço, Page Up/Page Down
• Setas visíveis nas bordas esquerda/direita
• Trilha de pontos na lateral direita → pula direto para um tópico
  (tópicos 01 a 08; as demais telas — capas, fechamento e a dinâmica
  final — não aparecem na trilha, só na sequência de avanço)

14 telas ao todo: 3 cards de abertura (capa do evento, missão/valores/
objetivo, apresentação das palestrantes) + a apresentação de 10 telas
já aprovada + a dinâmica de encerramento "A chave do despertar".


IMPORTANTE
-----------
Não edite os arquivos dentro de assets/ separadamente — todos foram
gerados a partir da mesma versão aprovada. Qualquer ajuste de conteúdo
deve ser pedido como um novo pedido de revisão, para manter a pasta
inteira consistente.
