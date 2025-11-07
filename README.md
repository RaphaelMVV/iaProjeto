🏗️ Arquitetura geral

O projeto será um app mobile + web low-code, com backend Laravel + IA OpenAI.

FlutterFlow (frontend)
   ⇅
Laravel (API REST)
   ⇅
MySQL (banco de dados)
   ⇅
OpenAI API (IA)


⸻

🎨 Frontend (App / Interface do Usuário)

🔹 Tecnologia: FlutterFlow￼
	•	Ferramenta low-code baseada em Flutter.
	•	Permite criar interfaces e lógica visualmente, sem programar tudo.
	•	Gera código Flutter (Dart), se quiser exportar depois.
	•	Faz chamadas REST para sua API Laravel (backend).
	•	Gerencia telas, autenticação, formulários e navegação.

📱 Funções no seu app:
	•	Tela Home (eventos e artigos).
	•	Páginas públicas (sobre, agenda, artigos).
	•	Login e área do membro (perfil, escala, avisos).
	•	Integração com API (GET/POST via REST API Connector).
	•	Armazenamento do token de login (JWT).

⸻

⚙️ Backend (Lógica e API)

🔹 Tecnologia: Laravel (PHP)￼
	•	Framework backend robusto, moderno e organizado.
	•	Responsável por gerenciar:
	•	autenticação e controle de acesso,
	•	leitura e gravação no banco MySQL,
	•	envio dos dados para o app (em formato JSON),
	•	integração com a IA (OpenAI API).

📦 Principais pacotes:
	•	laravel/sanctum → autenticação por token.
	•	openai-php/laravel → integração com ChatGPT / GPT-4.
	•	fruitcake/laravel-cors → permitir que o FlutterFlow acesse a API.
	•	laravel/tinker (opcional) → console interativo para testes.

📁 Responsabilidades do Laravel:
	•	CRUD de usuários, eventos, artigos, escalas, documentos.
	•	Endpoints REST (ex: /api/events, /api/articles, /api/me).
	•	Chamar a OpenAI para gerar resumos de sermões e devocionais automáticos.

⸻

🧠 Inteligência Artificial

🔹 Tecnologia: OpenAI API￼
	•	Usada para automatizar tarefas no app administrativo:
	•	Gerar resumos de sermões.
	•	Gerar devocionais curtos (tema, versículo, oração).
	•	Integrada ao Laravel via pacote openai-php/laravel.
	•	A API retorna texto (JSON) que pode ser salvo no banco ou publicado no app.

⸻

🗄️ Banco de Dados

🔹 Tecnologia: MySQL
	•	Sistema de banco relacional, ideal para Laravel.
	•	Armazena usuários, ministérios, eventos, artigos, escalas e documentos.
	•	A comunicação é feita via Eloquent ORM (Laravel).

📊 Principais tabelas:
	•	users
	•	ministries
	•	events
	•	articles
	•	schedules
	•	announcements
	•	documents
	•	(opcional) sermons

⸻

🧰 Ferramentas auxiliares

Categoria	Ferramenta	Uso
Editor de código	VS Code	editar backend Laravel
Gerenciador de pacotes	Composer	instalar dependências do Laravel
Servidor local	PHP built-in (php artisan serve)	rodar API localmente
Banco de dados visual	MySQL Workbench	ver e editar tabelas
Terminal	iTerm2 / Zsh	comandos e Git
Versionamento	Git + GitHub	controle do código
Testes de API	Postman / Insomnia	testar endpoints da API
Deploy futuro (opcional)	Render / Vercel / Hostinger	hospedar Laravel + banco


⸻

🌐 Fluxo de dados resumido
	1.	O app FlutterFlow faz login (POST /auth/login).
	2.	Laravel valida e devolve o token JWT (Sanctum).
	3.	FlutterFlow guarda o token e faz chamadas autenticadas.
	4.	Laravel consulta o MySQL e devolve os dados.
	5.	Para funções de IA, Laravel chama o endpoint da OpenAI.
	6.	O resultado (texto) é retornado ao app e salvo no banco.

⸻

🚀 Resumo rápido da stack

Camada	Tecnologia	Função principal
Frontend (App)	FlutterFlow (Flutter low-code)	Interface e UX
Backend	Laravel (PHP 10.x)	API, autenticação, lógica
Banco de dados	MySQL	Armazenamento
IA	OpenAI API (via openai-php/laravel)	Geração de texto inteligente
Versionamento	Git + GitHub	Código-fonte
Testes	Postman / Insomnia	Testar API local
Ambiente local	macOS (PHP, Composer, MySQL)	Desenvolvimento


⸻
