# Bíblia Online - Fortaleza da Fé

## 📖 Descrição
Este projeto disponibiliza a **Bíblia completa em português**, totalmente pesquisável, com suporte a seleção de livros, capítulos e versículos. Inclui também um **plano de leitura diária para 1 ano**, permitindo que os usuários acompanhem e completem a Bíblia seguindo um cronograma estruturado.

O objetivo é oferecer uma experiência de leitura interativa, com controle total do design e personalização, compatível com qualquer site ou aplicativo web.

---

## 🗂 Estrutura do Projeto

- `index.html` → Página principal com interface de busca de livros, capítulos e versículos, além do plano de leitura.  
- `style.css` → Estilos e layout do site (cores, fontes, responsividade).  
- `bible.json` → Arquivo JSON contendo todos os livros, capítulos e versículos da Bíblia em português.  
- `reading-plan.json` → Arquivo JSON com plano de leitura diária de 1 ano, mapeando os capítulos para cada dia.  
- `README.md` → Documentação do projeto.  

Exemplo de estrutura de pastas:

bible-project/
├── index.html
├── style.css
├── bible.json
├── reading-plan.json
└── README.md


---

## ⚙️ Como Usar

1. Clonar o repositório
```bash
git clone https://github.com/seu-usuario/bible-project.git
cd bible-project

2. Abrir localmente

Abra o arquivo index.html no navegador de sua preferência.

3. Funcionalidades

Consulta por livro, capítulo e versículo

Plano de leitura diária com indicação do(s) capítulo(s) a serem lidos em cada dia

Interface responsiva para desktops, tablets e celulares

4. Estrutura dos arquivos JSON
bible.json (exemplo)
{
  "Genesis": {
    "1": {
      "1": "No princípio, Deus criou os céus e a terra.",
      "2": "A terra era sem forma e vazia; havia trevas sobre a face do abismo..."
    },
    "2": { ... }
  },
  ...
}

reading-plan.json (exemplo)
{
  "day1": ["Genesis 1", "Genesis 2"],
  "day2": ["Genesis 3", "Genesis 4"],
  ...
  "day365": ["Revelation 21", "Revelation 22"]
}

🌐 Integração com o site

Suba os arquivos index.html, style.css, bible.json e reading-plan.json para seu servidor ou serviço de hospedagem (ex.: GitHub Pages, Hostinger, Netlify).

Link o style.css no seu index.html e adicione os scripts de busca e leitura conforme seu projeto.

Configure links ou botões no site principal para abrir a página da Bíblia Online.

🔧 Personalização

Você pode personalizar:

Cores, fontes e layout via style.css

Adição de versões adicionais da Bíblia criando novos arquivos JSON

Ajustes no plano de leitura para criar planos temáticos ou especiais

👤 Autor

Fortaleza da Fé

📜 Licença

Este projeto é de uso pessoal ou para projetos cristãos educativos. Para fins comerciais, favor consultar autorização.

💡 Observações

Para melhor performance, recomenda-se hospedar os arquivos JSON em um servidor que permita requisições rápidas (CDN, hospedagem própria ou GitHub Pages).

O plano de leitura é totalmente personalizável e pode ser adaptado para 6 meses, 1 ano ou qualquer período desejado.
