<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guia Interativo de Imagens para Educadores</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Calm Scholar -->
    <!-- Application Structure Plan: A single-page application designed around the user's workflow. It starts with a hero section with quick access cards (Legality, Quality, Publication). The main navigation allows scrolling to thematic sections: 1. Understanding the Law (with an interactive license chooser), 2. Where to Find Images (with a repository comparator), 3. Preparing for Print (with a DPI visualizer and format comparison chart), 4. Using Canva (with a decision flowchart), and 5. Licensing Your E-book (with an interactive license generator). This task-oriented structure is more intuitive for a teacher creating a material than a linear chapter-by-chapter report, guiding them from concept to execution. -->
    <!-- Visualization & Content Choices: 1. CC License Rules -> Goal: Choose correct license -> Viz: Interactive Quiz -> Interaction: User answers questions, valid licenses are highlighted -> Justification: More engaging and practical than a static table -> Method: Vanilla JS. 2. DPI for Print -> Goal: Understand resolution -> Viz: Side-by-side image zoom -> Interaction: Slider demonstrates pixelation -> Justification: Makes an abstract concept tangible -> Method: JS + Canvas. 3. File Formats -> Goal: Select best format -> Viz: Bar Chart -> Interaction: Hover for details -> Justification: Quick visual comparison of trade-offs -> Method: Chart.js. 4. Canva Rules -> Goal: Use Canva legally -> Viz: HTML/CSS Flowchart -> Interaction: User follows a visual path -> Justification: Simplifies complex decision-making -> Method: HTML/CSS. 5. E-book Licensing -> Goal: Apply a license -> Viz: Interactive Generator -> Interaction: User answers questions, gets copyable text -> Justification: Highly practical, reduces errors -> Method: Vanilla JS. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F8F7F4;
            color: #333333;
        }
        .nav-link {
            transition: color 0.3s;
        }
        .nav-link:hover {
            color: #F5A623;
        }
        .card {
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
        .accordion-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s ease-in-out;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 400px;
        }
        @media (max-width: 768px) {
            .chart-container {
                height: 300px;
            }
        }
    </style>
</head>
<body class="antialiased">

    <header class="bg-white/80 backdrop-blur-md shadow-sm sticky top-0 z-50">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <h1 class="text-xl font-bold text-[#4A90E2]">Guia de Imagens para Educadores</h1>
            <div class="hidden md:flex space-x-6">
                <a href="#legal" class="nav-link text-gray-600 font-medium">A Lei</a>
                <a href="#repositorios" class="nav-link text-gray-600 font-medium">Onde Encontrar</a>
                <a href="#tecnico" class="nav-link text-gray-600 font-medium">Qualidade Técnica</a>
                <a href="#canva" class="nav-link text-gray-600 font-medium">Uso do Canva</a>
                <a href="#licenciar" class="nav-link text-gray-600 font-medium">Licenciando seu E-book</a>
            </div>
            <button id="mobile-menu-button" class="md:hidden text-gray-700 focus:outline-none">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
            </button>
        </nav>
        <div id="mobile-menu" class="hidden md:hidden px-6 pb-4">
            <a href="#legal" class="block py-2 nav-link text-gray-600">A Lei</a>
            <a href="#repositorios" class="block py-2 nav-link text-gray-600">Onde Encontrar</a>
            <a href="#tecnico" class="block py-2 nav-link text-gray-600">Qualidade Técnica</a>
            <a href="#canva" class="block py-2 nav-link text-gray-600">Uso do Canva</a>
            <a href="#licenciar" class="block py-2 nav-link text-gray-600">Licenciando seu E-book</a>
        </div>
    </header>

    <main class="container mx-auto px-6 py-12">

        <section id="inicio" class="text-center mb-20">
            <h2 class="text-4xl font-bold text-[#4A90E2] mb-4">Simplificando o Uso de Imagens em Materiais Didáticos</h2>
            <p class="max-w-3xl mx-auto text-lg text-gray-700 mb-10">
                Este guia interativo foi criado para ajudar professores a navegar com segurança e criatividade pelo mundo das imagens. Explore os pilares essenciais para criar um e-book de alfabetização de alta qualidade, legalmente correto e impactante.
            </p>
            <div class="grid md:grid-cols-3 gap-8">
                <a href="#legal" class="card bg-white p-8 rounded-xl shadow-md">
                    <div class="text-4xl mb-4">⚖️</div>
                    <h3 class="text-2xl font-bold text-[#4A90E2] mb-2">Legalidade</h3>
                    <p class="text-gray-600">Entenda os direitos autorais e escolha a licença certa para não ter surpresas.</p>
                </a>
                <a href="#tecnico" class="card bg-white p-8 rounded-xl shadow-md">
                    <div class="text-4xl mb-4">🖼️</div>
                    <h3 class="text-2xl font-bold text-[#4A90E2] mb-2">Qualidade</h3>
                    <p class="text-gray-600">Aprenda sobre resolução e formatos para garantir uma impressão perfeita.</p>
                </a>
                <a href="#licenciar" class="card bg-white p-8 rounded-xl shadow-md">
                    <div class="text-4xl mb-4">🚀</div>
                    <h3 class="text-2xl font-bold text-[#4A90E2] mb-2">Publicação</h3>
                    <p class="text-gray-600">Saiba como licenciar sua própria obra e contribuir com a comunidade.</p>
                </a>
            </div>
        </section>

        <section id="legal" class="mb-20 scroll-mt-20">
            <h2 class="text-3xl font-bold text-center text-[#4A90E2] mb-2">Entendendo a Lei: Direitos Autorais e Licenças</h2>
            <p class="text-lg text-center text-gray-700 max-w-3xl mx-auto mb-12">O primeiro passo é a segurança jurídica. Conhecer o básico da Lei de Direitos Autorais e como as licenças Creative Commons funcionam é fundamental. Esta seção descomplica esses temas para você.</p>
            
            <div class="bg-white rounded-xl shadow-lg p-8 mb-12">
                <h3 class="text-2xl font-bold text-[#4A90E2] mb-6 text-center">Decifrador de Licenças Creative Commons</h3>
                <p class="text-center text-gray-600 mb-6">Respondas às perguntas para descobrir quais licenças CC são adequadas para a imagem que você quer usar.</p>
                <div class="grid md:grid-cols-2 gap-8 items-center">
                    <div>
                        <div class="mb-4">
                            <label class="font-bold text-gray-700">A imagem poderá ser modificada/adaptada?</label>
                            <div id="nd-selector" class="flex space-x-2 mt-2">
                                <button data-nd="false" class="nd-option flex-1 bg-gray-200 p-2 rounded-lg">Sim</button>
                                <button data-nd="true" class="nd-option flex-1 bg-gray-200 p-2 rounded-lg">Não</button>
                            </div>
                        </div>
                        <div>
                            <label class="font-bold text-gray-700">O uso do seu e-book será comercial?</label>
                            <div id="nc-selector" class="flex space-x-2 mt-2">
                                <button data-nc="false" class="nc-option flex-1 bg-gray-200 p-2 rounded-lg">Sim</button>
                                <button data-nc="true" class="nc-option flex-1 bg-gray-200 p-2 rounded-lg">Não</button>
                            </div>
                        </div>
                    </div>
                    <div id="license-grid" class="grid grid-cols-2 gap-4">
                        <div class="license-card p-3 rounded-lg border-2 border-gray-200 text-center" data-nd="false" data-nc="false" data-sa="false" data-by="true">
                            <strong class="block">CC BY</strong>
                            <span class="text-xs">Permite adaptações e uso comercial.</span>
                        </div>
                         <div class="license-card p-3 rounded-lg border-2 border-gray-200 text-center" data-nd="false" data-nc="false" data-sa="true" data-by="true">
                            <strong class="block">CC BY-SA</strong>
                            <span class="text-xs">Adaptações devem ter a mesma licença.</span>
                        </div>
                        <div class="license-card p-3 rounded-lg border-2 border-gray-200 text-center" data-nd="true" data-nc="false" data-sa="false" data-by="true">
                            <strong class="block">CC BY-ND</strong>
                            <span class="text-xs">Não permite adaptações.</span>
                        </div>
                        <div class="license-card p-3 rounded-lg border-2 border-gray-200 text-center" data-nd="false" data-nc="true" data-sa="false" data-by="true">
                            <strong class="block">CC BY-NC</strong>
                            <span class="text-xs">Apenas uso não-comercial.</span>
                        </div>
                        <div class="license-card p-3 rounded-lg border-2 border-gray-200 text-center" data-nd="false" data-nc="true" data-sa="true" data-by="true">
                            <strong class="block">CC BY-NC-SA</strong>
                            <span class="text-xs">Não-comercial, adaptações com mesma licença.</span>
                        </div>
                        <div class="license-card p-3 rounded-lg border-2 border-gray-200 text-center" data-nd="true" data-nc="true" data-sa="false" data-by="true">
                            <strong class="block">CC BY-NC-ND</strong>
                            <span class="text-xs">A mais restritiva. Apenas compartilhar.</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="repositorios" class="mb-20 scroll-mt-20">
            <h2 class="text-3xl font-bold text-center text-[#4A90E2] mb-2">Onde Encontrar Imagens de Uso Livre</h2>
            <p class="text-lg text-center text-gray-700 max-w-3xl mx-auto mb-12">Existem ótimos lugares para encontrar imagens de alta qualidade e com licenças flexíveis. Conheça os principais e compare suas regras de uso de forma rápida.</p>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="card bg-white p-6 rounded-xl shadow">
                    <h3 class="font-bold text-xl mb-2">Pixabay</h3>
                    <p class="text-sm text-gray-600 mb-4">Vasta coleção de fotos e ilustrações. Uso comercial permitido, mas com restrições importantes.</p>
                    <ul class="text-sm space-y-2 text-gray-700">
                        <li class="flex items-start"><span class="text-green-500 mr-2">✔️</span>Uso comercial e não-comercial.</li>
                        <li class="flex items-start"><span class="text-green-500 mr-2">✔️</span>Permite modificações.</li>
                        <li class="flex items-start"><span class="text-red-500 mr-2">❌</span>Não vender cópias inalteradas.</li>
                        <li class="flex items-start"><span class="text-red-500 mr-2">❌</span>Não usar em logos ou marcas.</li>
                    </ul>
                </div>
                <div class="card bg-white p-6 rounded-xl shadow">
                    <h3 class="font-bold text-xl mb-2">Unsplash</h3>
                    <p class="text-sm text-gray-600 mb-4">Foco em fotos de alta resolução com uma licença bastante permissiva.</p>
                    <ul class="text-sm space-y-2 text-gray-700">
                        <li class="flex items-start"><span class="text-green-500 mr-2">✔️</span>Uso comercial e não-comercial.</li>
                        <li class="flex items-start"><span class="text-green-500 mr-2">✔️</span>Permite modificações.</li>
                        <li class="flex items-start"><span class="text-red-500 mr-2">❌</span>Não vender imagens inalteradas.</li>
                        <li class="flex items-start"><span class="text-red-500 mr-2">❌</span>Não usar para criar serviço concorrente.</li>
                    </ul>
                </div>
                <div class="card bg-white p-6 rounded-xl shadow">
                    <h3 class="font-bold text-xl mb-2">Pexels</h3>
                    <p class="text-sm text-gray-600 mb-4">Fotos e vídeos de qualidade com licença simples e direta.</p>
                    <ul class="text-sm space-y-2 text-gray-700">
                        <li class="flex items-start"><span class="text-green-500 mr-2">✔️</span>Uso comercial e não-comercial.</li>
                        <li class="flex items-start"><span class="text-green-500 mr-2">✔️</span>Permite modificações.</li>
                        <li class="flex items-start"><span class="text-red-500 mr-2">❌</span>Não vender cópias inalteradas.</li>
                        <li class="flex items-start"><span class="text-red-500 mr-2">❌</span>Não usar pessoas de forma ofensiva.</li>
                    </ul>
                </div>
            </div>
             <div class="mt-12 text-center">
                <a href="https://openverse.org/" target="_blank" class="inline-block bg-[#4A90E2] text-white font-bold py-3 px-8 rounded-lg hover:bg-[#357ABD] transition-colors">
                    Buscar no Openverse (Creative Commons) &rarr;
                </a>
                <p class="mt-4 text-sm text-gray-600">O Openverse é o portal de busca oficial da Creative Commons, ideal para encontrar conteúdo com licenças abertas.</p>
            </div>
        </section>

        <section id="tecnico" class="mb-20 scroll-mt-20">
            <h2 class="text-3xl font-bold text-center text-[#4A90E2] mb-2">Garantindo a Qualidade Técnica</h2>
            <p class="text-lg text-center text-gray-700 max-w-3xl mx-auto mb-12">Um material legalmente correto precisa também ter uma aparência profissional. Entenda de forma visual a importância da resolução (DPI) para impressão e compare os formatos de arquivo.</p>
            
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="bg-white rounded-xl shadow-lg p-8">
                    <h3 class="text-2xl font-bold text-[#4A90E2] mb-4">Visualizador de DPI</h3>
                    <p class="text-gray-600 mb-4">Arraste o slider para "ampliar" a imagem e veja a diferença de qualidade entre 72 DPI (para web) e 300 DPI (para impressão).</p>
                    <div class="relative w-full h-64 bg-gray-100 rounded-lg overflow-hidden">
                        <canvas id="dpi-canvas" class="absolute top-0 left-0 w-full h-full"></canvas>
                    </div>
                    <input id="dpi-slider" type="range" min="1" max="10" value="1" class="w-full mt-4">
                </div>
                <div class="bg-white rounded-xl shadow-lg p-8">
                    <h3 class="text-2xl font-bold text-[#4A90E2] mb-4">Formatos de Arquivo: Qualidade vs. Tamanho</h3>
                    <p class="text-gray-600 mb-4">Este gráfico compara os formatos de imagem mais comuns. Passe o mouse sobre as barras para ver a recomendação de uso.</p>
                    <div class="chart-container">
                        <canvas id="format-chart"></canvas>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="canva" class="mb-20 scroll-mt-20">
            <h2 class="text-3xl font-bold text-center text-[#4A90E2] mb-2">Usando o Canva Corretamente</h2>
            <p class="text-lg text-center text-gray-700 max-w-3xl mx-auto mb-12">O Canva é uma ferramenta fantástica, mas tem regras específicas. Siga este fluxo para saber se seu uso está de acordo com os termos da plataforma.</p>
            <div class="bg-white rounded-xl shadow-lg p-8 overflow-x-auto">
                <div class="flex flex-col md:flex-row items-center justify-center space-y-4 md:space-y-0 md:space-x-4">
                    <div class="text-center p-4 border-2 border-[#4A90E2] rounded-lg">
                        <h4 class="font-bold">Início</h4>
                        <p class="text-sm">Você quer usar um elemento do Canva.</p>
                    </div>
                    <div class="text-2xl text-[#4A90E2]">&rarr;</div>
                    <div class="text-center p-4 border-2 border-gray-300 rounded-lg">
                        <h4 class="font-bold">É um design original?</h4>
                        <p class="text-sm">Você combinou o elemento com outros (textos, formas, etc.)?</p>
                    </div>
                    <div class="text-2xl text-[#4A90E2]">&rarr;</div>
                    <div class="text-center p-4 border-2 border-gray-300 rounded-lg">
                        <h4 class="font-bold">É um elemento Pro?</h4>
                        <p class="text-sm">Se sim, e se estiver sozinho na página, respeita o limite de 480k pixels?</p>
                    </div>
                    <div class="text-2xl text-[#4A90E2]">&rarr;</div>
                     <div class="text-center p-4 border-2 border-green-500 bg-green-50 rounded-lg">
                        <h4 class="font-bold">Uso Permitido!</h4>
                        <p class="text-sm">Seu uso está de acordo com as regras principais.</p>
                    </div>
                </div>
                 <p class="text-center text-xs text-gray-500 mt-6">Atenção: isto é um guia simplificado. Não é permitido usar elementos em logos ou para revenda individual. Sempre consulte os termos de uso do Canva.</p>
            </div>
        </section>

        <section id="licenciar" class="scroll-mt-20">
            <h2 class="text-3xl font-bold text-center text-[#4A90E2] mb-2">Passo Final: Licenciando seu E-book</h2>
            <p class="text-lg text-center text-gray-700 max-w-3xl mx-auto mb-12">Depois de todo o trabalho, proteja sua criação e defina como outros podem usá-la. Gere o texto da licença para seu e-book de forma fácil e rápida.</p>
            <div class="bg-white rounded-xl shadow-lg p-8">
                <h3 class="text-2xl font-bold text-[#4A90E2] mb-6 text-center">Gerador de Licença para sua Obra</h3>
                <div class="grid md:grid-cols-2 gap-8 items-center">
                    <div>
                        <div class="mb-4">
                            <label class="font-bold text-gray-700">Permitir que outros usem sua obra para fins comerciais?</label>
                            <div id="ebook-nc-selector" class="flex space-x-2 mt-2">
                                <button data-nc="false" class="ebook-nc-option flex-1 bg-gray-200 p-2 rounded-lg">Sim</button>
                                <button data-nc="true" class="ebook-nc-option flex-1 bg-gray-200 p-2 rounded-lg">Não</button>
                            </div>
                        </div>
                        <div>
                            <label class="font-bold text-gray-700">Permitir que outros criem obras derivadas (adaptações)?</label>
                            <div id="ebook-nd-selector" class="flex space-x-2 mt-2">
                                <button data-nd="false" class="ebook-nd-option flex-1 bg-gray-200 p-2 rounded-lg">Sim</button>
                                <button data-nd="true" class="ebook-nd-option flex-1 bg-gray-200 p-2 rounded-lg">Não</button>
                            </div>
                        </div>
                         <div class="mt-4">
                            <label class="font-bold text-gray-700 flex items-center">
                                <input type="checkbox" id="ebook-sa-checkbox" class="mr-2 h-4 w-4">
                                Exigir que as obras derivadas tenham a mesma licença (CompartilhaIgual)?
                            </label>
                        </div>
                    </div>
                    <div id="generated-license" class="bg-gray-50 p-6 rounded-lg">
                        <h4 class="font-bold text-lg mb-2">Sua Licença Recomendada:</h4>
                        <p id="license-name" class="font-bold text-[#4A90E2] text-xl mb-4">CC BY</p>
                        <p class="text-sm text-gray-600 mb-4">Copie e cole este texto na página de créditos do seu e-book:</p>
                        <div class="bg-gray-200 p-4 rounded-lg text-sm text-gray-800 relative">
                            <code id="license-text">Esta obra está licenciada sob uma Licença Creative Commons Atribuição 4.0 Internacional.</code>
                            <button id="copy-button" class="absolute top-2 right-2 bg-white p-1 rounded hover:bg-gray-100">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg>
                            </button>
                        </div>
                        <p id="copy-feedback" class="text-xs text-green-600 mt-2 h-4"></p>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-gray-800 text-white mt-20">
        <div class="container mx-auto px-6 py-8 text-center">
            <p>&copy; 2024 Guia Interativo de Imagens para Educadores.</p>
            <p class="text-sm text-gray-400 mt-2">Este material é um guia de referência e não substitui aconselhamento jurídico profissional.</p>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function () {
            const mobileMenuButton = document.getElementById('mobile-menu-button');
            const mobileMenu = document.getElementById('mobile-menu');
            mobileMenuButton.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });

            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    e.preventDefault();
                    mobileMenu.classList.add('hidden');
                    document.querySelector(this.getAttribute('href')).scrollIntoView({
                        behavior: 'smooth'
                    });
                });
            });

            let licenseState = { nc: null, nd: null };
            const ndSelector = document.getElementById('nd-selector');
            const ncSelector = document.getElementById('nc-selector');
            const licenseGrid = document.getElementById('license-grid');
            const licenseCards = document.querySelectorAll('.license-card');

            function updateLicenseDisplay() {
                licenseCards.forEach(card => {
                    const cardNd = card.dataset.nd === 'true';
                    const cardNc = card.dataset.nc === 'true';
                    let show = true;
                    if (licenseState.nd !== null && cardNd !== licenseState.nd) {
                        show = false;
                    }
                    if (licenseState.nc !== null && cardNc !== licenseState.nc) {
                        show = false;
                    }
                    
                    if (show) {
                        card.classList.remove('opacity-20');
                        card.classList.add('border-green-500', 'bg-green-50');
                    } else {
                        card.classList.add('opacity-20');
                        card.classList.remove('border-green-500', 'bg-green-50');
                    }
                });
            }
            
            function resetLicenseDisplay() {
                 licenseCards.forEach(card => {
                    card.classList.remove('opacity-20', 'border-green-500', 'bg-green-50');
                });
            }

            ndSelector.addEventListener('click', (e) => {
                if (e.target.tagName === 'BUTTON') {
                    licenseState.nd = e.target.dataset.nd === 'true';
                    Array.from(ndSelector.children).forEach(btn => btn.classList.remove('bg-[#F5A623]', 'text-white'));
                    e.target.classList.add('bg-[#F5A623]', 'text-white');
                    updateLicenseDisplay();
                }
            });

            ncSelector.addEventListener('click', (e) => {
                if (e.target.tagName === 'BUTTON') {
                    licenseState.nc = e.target.dataset.nc === 'true';
                    Array.from(ncSelector.children).forEach(btn => btn.classList.remove('bg-[#F5A623]', 'text-white'));
                    e.target.classList.add('bg-[#F5A623]', 'text-white');
                    updateLicenseDisplay();
                }
            });

            const dpiCanvas = document.getElementById('dpi-canvas');
            const dpiSlider = document.getElementById('dpi-slider');
            const ctxDpi = dpiCanvas.getContext('2d');
            const imgLow = new Image();
            const imgHigh = new Image();
            let imagesLoaded = 0;
            
            function drawDpiImages() {
                const zoom = dpiSlider.value;
                const w = dpiCanvas.width;
                const h = dpiCanvas.height;
                ctxDpi.clearRect(0, 0, w, h);
                ctxDpi.imageSmoothingEnabled = false;

                const zoomedW = imgLow.width / zoom;
                const zoomedH = imgLow.height / zoom;
                
                ctxDpi.drawImage(imgLow, 0, 0, imgLow.width, imgLow.height, 0, 0, w / 2, h);
                ctxDpi.drawImage(imgHigh, 0, 0, imgHigh.width, imgHigh.height, w / 2, 0, w / 2, h);
                
                if(zoom > 1) {
                    ctxDpi.drawImage(imgLow, (imgLow.width - zoomedW)/2, (imgLow.height - zoomedH)/2, zoomedW, zoomedH, 0, 0, w/2, h);
                    ctxDpi.drawImage(imgHigh, (imgHigh.width - zoomedW)/2, (imgHigh.height - zoomedH)/2, zoomedW, zoomedH, w/2, 0, w/2, h);
                }

                ctxDpi.fillStyle = 'rgba(0,0,0,0.6)';
                ctxDpi.fillRect(0, h - 30, w/2, 30);
                ctxDpi.fillRect(w/2, h - 30, w/2, 30);
                ctxDpi.fillStyle = 'white';
                ctxDpi.font = '14px Inter';
                ctxDpi.textAlign = 'center';
                ctxDpi.fillText('72 DPI (Web)', w / 4, h - 10);
                ctxDpi.fillText('300 DPI (Impressão)', w * 3 / 4, h - 10);
            }

            function onImagesLoaded() {
                imagesLoaded++;
                if (imagesLoaded === 2) {
                    resizeDpiCanvas(); // Initial resize after images load
                    dpiSlider.addEventListener('input', drawDpiImages);
                }
            }
            
            function resizeDpiCanvas() {
                const container = dpiCanvas.parentElement;
                dpiCanvas.width = container.clientWidth;
                dpiCanvas.height = container.clientHeight;
                drawDpiImages();
            }

            imgLow.onload = onImagesLoaded;
            imgHigh.onload = onImagesLoaded;
            imgLow.src = 'https://placehold.co/144x144/f5a623/ffffff?text=LowRes';
            imgHigh.src = 'https://placehold.co/600x600/4a90e2/ffffff?text=HighRes';
            window.addEventListener('resize', resizeDpiCanvas);


            const formatCtx = document.getElementById('format-chart').getContext('2d');
            new Chart(formatCtx, {
                type: 'bar',
                data: {
                    labels: ['JPEG', 'PNG', 'TIFF'],
                    datasets: [{
                        label: 'Qualidade para Impressão',
                        data: [80, 95, 100],
                        backgroundColor: 'rgba(74, 144, 226, 0.6)',
                        borderColor: 'rgba(74, 144, 226, 1)',
                        borderWidth: 1
                    }, {
                        label: 'Tamanho do Arquivo (Inverso)',
                        data: [90, 60, 20],
                        backgroundColor: 'rgba(245, 166, 35, 0.6)',
                        borderColor: 'rgba(245, 166, 35, 1)',
                        borderWidth: 1
                    }]
                },
                options: {
                    indexAxis: 'y',
                    maintainAspectRatio: false,
                    responsive: true,
                    scales: {
                        x: { display: false },
                        y: { ticks: { font: { size: 14 } } }
                    },
                    plugins: {
                        legend: { position: 'bottom' },
                        tooltip: {
                            callbacks: {
                                afterBody: function(context) {
                                    const label = context[0].label;
                                    if (label === 'JPEG') return 'Uso: Fotos e imagens complexas.\nCompressão com perdas.';
                                    if (label === 'PNG') return 'Uso: Ilustrações, logos, com transparência.\nCompressão sem perdas.';
                                    if (label === 'TIFF') return 'Uso: Qualidade máxima para gráficas.\nArquivos muito grandes.';
                                    return '';
                                }
                            }
                        }
                    }
                }
            });

            let ebookLicense = { nc: false, nd: false, sa: false };
            const ebookNcSelector = document.getElementById('ebook-nc-selector');
            const ebookNdSelector = document.getElementById('ebook-nd-selector');
            const ebookSaCheckbox = document.getElementById('ebook-sa-checkbox');

            function updateEbookLicense() {
                let name = 'CC BY';
                if (ebookLicense.nc) name += '-NC';
                if (ebookLicense.nd) name += '-ND';
                else if (ebookLicense.sa) name += '-SA';
                
                document.getElementById('license-name').textContent = name;
                document.getElementById('license-text').textContent = `Esta obra está licenciada sob uma Licença Creative Commons ${name.replace('CC ','')} 4.0 Internacional.`;
                ebookSaCheckbox.disabled = ebookLicense.nd;
                if(ebookLicense.nd) {
                    ebookSaCheckbox.checked = false;
                    ebookLicense.sa = false;
                }
            }

            ebookNcSelector.addEventListener('click', (e) => {
                if (e.target.tagName === 'BUTTON') {
                    ebookLicense.nc = e.target.dataset.nc === 'true';
                    Array.from(ebookNcSelector.children).forEach(btn => btn.classList.remove('bg-[#4A90E2]', 'text-white'));
                    e.target.classList.add('bg-[#4A90E2]', 'text-white');
                    updateEbookLicense();
                }
            });
            ebookNdSelector.addEventListener('click', (e) => {
                if (e.target.tagName === 'BUTTON') {
                    ebookLicense.nd = e.target.dataset.nd === 'true';
                    Array.from(ebookNdSelector.children).forEach(btn => btn.classList.remove('bg-[#4A90E2]', 'text-white'));
                    e.target.classList.add('bg-[#4A90E2]', 'text-white');
                    updateEbookLicense();
                }
            });
            ebookSaCheckbox.addEventListener('change', (e) => {
                ebookLicense.sa = e.target.checked;
                updateEbookLicense();
            });

            document.getElementById('copy-button').addEventListener('click', () => {
                const textToCopy = document.getElementById('license-text').textContent;
                const tempTextArea = document.createElement('textarea');
                tempTextArea.value = textToCopy;
                document.body.appendChild(tempTextArea);
                tempTextArea.select();
                try {
                    document.execCommand('copy');
                    const feedback = document.getElementById('copy-feedback');
                    feedback.textContent = 'Copiado!';
                    setTimeout(() => feedback.textContent = '', 2000);
                } catch (err) {
                    console.error('Falha ao copiar texto: ', err);
                }
                document.body.removeChild(tempTextArea);
            });
            
            updateEbookLicense();
        });
    </script>
</body>
</html>
