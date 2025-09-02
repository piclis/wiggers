<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mundo da Tecnologia da Informação</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
 
  <style>
    :root {
      --primary-color: #4a1d96;
      --secondary-color: #7e3af2;
      --accent-color: #a855f7;
      --light-bg: #f8f9fc;
      --dark-text: #1f2937;
      --light-text: #f9fafb;
    }
    
    body {
      font-family: 'Poppins', 'Segoe UI', sans-serif;
      background-color: var(--light-bg);
      color: var(--dark-text);
      line-height: 1.7;
    }
 
    header.site-header {
      background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
      color: var(--light-text);
      padding: 3rem 1rem;
      text-align: center;
      border-bottom: 5px solid var(--accent-color);
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
 
    header .site-title {
      font-size: 2.5rem;
      font-weight: 700;
      margin-bottom: 0.5rem;
    }
 
    header .site-subtitle {
      font-size: 1.1rem;
      opacity: 0.9;
    }
 
    .main-title {
      color: var(--primary-color);
      font-weight: 700;
      margin: 2.5rem 0;
      text-align: center;
      position: relative;
      padding-bottom: 15px;
    }
    
    .main-title:after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100px;
      height: 4px;
      background: var(--accent-color);
      border-radius: 2px;
    }
 
    .accordion-button {
      background-color: #fff;
      font-weight: 600;
      color: var(--primary-color);
      border: 1px solid #e5e7eb;
      border-radius: 8px !important;
      margin-bottom: 10px;
      transition: all 0.3s ease;
      padding: 1.2rem;
    }
 
    .accordion-button:not(.collapsed) {
      background-color: var(--primary-color);
      color: #fff;
      box-shadow: 0 5px 15px rgba(126, 58, 242, 0.2);
    }
    
    .accordion-button:after {
      background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' fill='%234a1d96'%3e%3cpath fill-rule='evenodd' d='M1.646 4.646a.5.5 0 0 1 .708 0L8 10.293l5.646-5.647a.5.5 0 0 1 .708.708l-6 6a.5.5 0 0 1-.708 0l-6-6a.5.5 0 0 1 0-.708z'/%3e%3c/svg%3e");
    }
    
    .accordion-button:not(.collapsed):after {
      background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' fill='%23fff'%3e%3cpath fill-rule='evenodd' d='M1.646 4.646a.5.5 0 0 1 .708 0L8 10.293l5.646-5.647a.5.5 0 0 1 .708.708l-6 6a.5.5 0 0 1-.708 0l-6-6a.5.5 0 0 1 0-.708z'/%3e%3c/svg%3e");
    }
 
    .accordion-body {
      background: #fff;
      border-left: 4px solid var(--accent-color);
      padding: 1.5rem;
      border-radius: 0 0 8px 8px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
    }
 
    .accordion-body ul {
      padding-left: 1.5rem;
    }
    
    .accordion-body ul li {
      margin-bottom: 0.5rem;
    }
    
    pre {
      background-color: #f3f4f6;
      padding: 1rem;
      border-radius: 6px;
      overflow-x: auto;
      border-left: 3px solid var(--accent-color);
    }
    
    code {
      color: var(--primary-color);
      font-family: 'Fira Code', monospace;
    }
 
    footer.site-footer {
      background: linear-gradient(135deg, var(--dark-text), #111827);
      color: var(--light-text);
      padding: 3rem 1rem;
      margin-top: 4rem;
    }
 
    footer a {
      color: #93c5fd;
      text-decoration: none;
      transition: all 0.3s ease;
    }
 
    footer a:hover {
      color: #fff;
      text-decoration: underline;
    }
 
    .footer-links li {
      margin: 0 0.8rem;
    }
    
    .social-icons {
      font-size: 1.5rem;
      margin-top: 1rem;
    }
    
    .social-icons a {
      margin: 0 0.5rem;
      color: #c7d2fe;
    }
    
    .badge {
      background-color: var(--accent-color);
      margin-right: 8px;
      padding: 5px 10px;
      border-radius: 20px;
      font-size: 0.8rem;
    }
  </style>
</head>
<body>
  <!-- HEADER -->
  <header class="site-header">
    <div class="container">
      <div class="header-content">
        <h1 class="site-title">Explorando as Áreas de Tecnologia da Informação</h1>
        <p class="site-subtitle">Desenvolvido por: Arthur Wiggers</p>
      </div>
    </div>
  </header>
 
  <!-- CONTEÚDO -->
  <div class="container my-5">
    <h1 class="main-title">Principais Tópicos de TI</h1>
    <div class="accordion shadow-lg rounded-4" id="accordionTI">
     
      <!-- Item 1 -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading1">
          <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#item1" aria-expanded="true" aria-controls="item1">
            <span class="badge">1</span> Introdução ao Git
          </button>
        </h2>
        <div id="item1" class="accordion-collapse collapse show" aria-labelledby="heading1" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <p>Git é um sistema de versionamento de código distribuído, desenvolvido por Linus Torvalds em 2005, que também é conhecido como criador do Linux. Esta ferramenta permite o gerenciamento e acompanhamento de modificações em arquivos, sendo especialmente útil no desenvolvimento de software.</p>
            <p>Principais funcionalidades:</p>
            <ul>
              <li>Gerenciar diferentes versões de um projeto</li>
              <li>Permitir colaboração em equipe mantendo histórico completo</li>
              <li>Reverter para versões anteriores quando necessário</li>
              <li>Trabalhar offline e posteriormente sincronizar com repositórios remotos</li>
            </ul>
            <p>Sua arquitetura distribuída garante que cada desenvolvedor possua uma cópia integral do repositório, incluindo todo histórico, proporcionando maior segurança e autonomia.</p>
          </div>
        </div>
      </div>
 
      <!-- Item 2 -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading2">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item2" aria-expanded="false" aria-controls="item2">
            <span class="badge">2</span> Entendendo o GitHub
          </button>
        </h2>
        <div id="item2" class="accordion-collapse collapse" aria-labelledby="heading2" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <p>GitHub é uma plataforma de hospedagem baseada na nuvem que utiliza o Git como sistema de controle de versão. Funciona como um repositório central para armazenar projetos e compartilhar código com outros desenvolvedores.</p>
            <p>Vantagens principais:</p>
            <ul>
              <li>Hospedagem de repositórios Git remotos</li>
              <li>Facilitação do trabalho colaborativo entre desenvolvedores</li>
              <li>Oferece funcionalidades como pull requests, issues e actions para organização de projetos</li>
              <li>Integração simplificada com ferramentas de automação, testes e implantação</li>
            </ul>
            <p>Resumidamente: o Git controla as versões do seu projeto, enquanto o GitHub é a plataforma onde você armazena e compartilha esse projeto.</p>
          </div>
        </div>
      </div>
      
      <!-- Diferença Git x GitHub -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading3">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item3" aria-expanded="false" aria-controls="item3">
            <span class="badge">3</span> Distinção entre Git e GitHub
          </button>
        </h2>
        <div id="item3" class="accordion-collapse collapse" aria-labelledby="heading3" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <p><strong>Git:</strong> É o software instalado localmente no computador. Permite criar, versionar e administrar projetos de forma local.</p>
            <p><strong>GitHub:</strong> É um serviço online que hospeda projetos baseados em Git e facilita a colaboração e compartilhamento.</p>
            <p>📌 <strong>Exemplo prático:</strong> Você pode utilizar o Git sem conexão com a internet, mas para compartilhar seu projeto com outras pessoas (ou colaborar em equipe), precisa de um serviço remoto como o GitHub.</p>
          </div>
        </div>
      </div>
 
      <!-- Comandos Linux -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading4">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item4" aria-expanded="false" aria-controls="item4">
            <span class="badge">4</span> Comandos Linux essenciais no Git Bash
          </button>
        </h2>
        <div id="item4" class="accordion-collapse collapse" aria-labelledby="heading4" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <p>Comandos fundamentais para navegação e manipulação de arquivos:</p>
            <ul>
              <li><strong>pwd</strong> → exibe o diretório atual (caminho completo onde você está localizado)</li>
              <li><strong>ls</strong> → lista os arquivos e pastas presentes no diretório atual</li>
              <li><strong>cd nome_da_pasta</strong> → acessa uma pasta específica</li>
              <li><strong>cd ..</strong> → retorna para o diretório anterior</li>
              <li><strong>mkdir nome_da_pasta</strong> → cria uma nova pasta/diretório</li>
              <li><strong>rm nome_do_arquivo</strong> → remove um arquivo permanentemente</li>
              <li><strong>rm -r nome_da_pasta</strong> → exclui uma pasta e todo seu conteúdo</li>
              <li><strong>clear</strong> → limpa o terminal</li>
            </ul>
          </div>
        </div>
      </div>
 
      <!-- Comandos Linux do README -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading5">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item5" aria-expanded="false" aria-controls="item5">
            <span class="badge">5</span> Comandos Linux mencionados no README.md
          </button>
        </h2>
        <div id="item5" class="accordion-collapse collapse" aria-labelledby="heading5" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <p>Conforme exemplificado no repositório referenciado:</p>
            <ul>
              <li><strong>ls</strong> → exibe os arquivos existentes no diretório</li>
              <li><strong>cd</strong> → possibilita navegar entre diretórios</li>
              <li><strong>pwd</strong> → mostra o caminho absoluto do diretório atual</li>
              <li><strong>mkdir</strong> → cria novos diretórios (pastas)</li>
              <li><strong>rm</strong> → remove arquivos e diretórios</li>
            </ul>
            <p>Estes comandos são fundamentais para preparar o ambiente antes de utilizar o Git.</p>
          </div>
        </div>
      </div>
 
      <!-- Criar repositório -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading6">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item6" aria-expanded="false" aria-controls="item6">
            <span class="badge">6</span> Criando um repositório no GitHub
          </button>
        </h2>
        <div id="item6" class="accordion-collapse collapse" aria-labelledby="heading6" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <ul>
              <li>Acesse o GitHub e faça login em sua conta</li>
              <li>Clique no botão <strong>New Repository</strong></li>
              <li>Defina um nome para o repositório</li>
              <li>Adicione uma descrição (opcional)</li>
              <li>Selecione a visibilidade (público ou privado)</li>
              <li>Clique em <strong>Create Repository</strong></li>
              <li>Copie a URL do repositório criado para conectar com seu projeto local</li>
            </ul>
          </div>
        </div>
      </div>
 
      <!-- Ligar projeto local -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading7">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item7" aria-expanded="false" aria-controls="item7">
            <span class="badge">7</span> Conectando um projeto local ao GitHub
          </button>
        </h2>
        <div id="item7" class="accordion-collapse collapse" aria-labelledby="heading7" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <p>Para projetos já existentes em sua máquina, execute os seguintes comandos:</p>
<pre><code>git init
git add .
git commit -m "Versão inicial"
git remote add origin URL_DO_REPOSITORIO
git push -u origin main
</code></pre>
          </div>
        </div>
      </div>
 
      <!-- Criar versão -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading8">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item8" aria-expanded="false" aria-controls="item8">
            <span class="badge">8</span> Como criar uma versão com Git
          </button>
        </h2>
        <div id="item8" class="accordion-collapse collapse" aria-labelledby="heading8" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <p>No Git, cada "versão" é denominada commit. Para criar uma versão:</p>
<pre><code>git add .
git commit -m "Descrição das alterações realizadas"
</code></pre>
            <p>Cada commit fica registrado no histórico, permitindo retornar a versões anteriores quando necessário.</p>
          </div>
        </div>
      </div>
 
      <!-- Enviar para o GitHub -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading9">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item9" aria-expanded="false" aria-controls="item9">
            <span class="badge">9</span> Enviando alterações para o GitHub
          </button>
        </h2>
        <div id="item9" class="accordion-collapse collapse" aria-labelledby="heading9" data-bs-parent="#accordionTI">
          <div class="accordion-body">
<pre><code>git add .
git commit -m "Mensagem descritiva do commit"
git push origin main
</code></pre>
            <p>Este processo garante que as modificações locais sejam atualizadas no repositório remoto.</p>
          </div>
        </div>
      </div>
 
      <!-- Rodapé com nome -->
      <div class="accordion-item border-0 mb-3">
        <h2 class="accordion-header" id="heading10">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#item10" aria-expanded="false" aria-controls="item10">
            <span class="badge">10</span> Adicionando rodapé com identificação
          </button>
        </h2>
        <div id="item10" class="accordion-collapse collapse" aria-labelledby="heading10" data-bs-parent="#accordionTI">
          <div class="accordion-body">
            <p>No final do arquivo HTML ou README, inclua um rodapé de identificação, por exemplo:</p>
<pre><code>&lt;footer&gt;
  Desenvolvido por: Arthur Wiggers
&lt;/footer&gt;
</code></pre>
<p>Para arquivos README.md no GitHub:</p>
<pre><code>---
Desenvolvido por: Arthur Wiggers    
</code></pre>
          </div>
        </div>
      </div>
 
    </div>
  </div>
  
  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container">
      <div class="row">
        <div class="col-md-6 text-center text-md-start">
          <p>&copy; 2025 Todos os direitos reservados.</p>
        </div>
        <div class="col-md-6 text-center text-md-end">
          <ul class="footer-links list-unstyled d-flex justify-content-center justify-content-md-end gap-4 mb-3">
            <li><a href="#"><i class="fas fa-info-circle me-1"></i> Sobre</a></li>
            <li><a href="#"><i class="fas fa-envelope me-1"></i> Contato</a></li>
            <li><a href="#"><i classfab fa-github me-1"></i> Repositórios</a></li>
          </ul>
          <div class="social-icons">
            <a href="#"><i class="fab fa-github"></i></a>
            <a href="#"><i class="fab fa-linkedin"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
          </div>
        </div>
      </div>
    </div>
  </footer>
 
  <!-- Bootstrap JS -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
