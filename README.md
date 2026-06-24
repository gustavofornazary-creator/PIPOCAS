# PIPOCAS
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pipocas Doces • O Sabor que Vicia!</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" rel="stylesheet">
  <style>
    body { font-family: 'Poppins', system-ui, sans-serif; }
    .hero-bg {
      background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1622484212850-5c9e2b2e8b0a?ixlib=rb-4.0.3&auto=format&fit=crop&q=80');
      background-size: cover;
      background-position: center;
    }
  </style>
</head>
<body class="bg-yellow-50 text-gray-800">

  <!-- Header -->
  <header class="bg-amber-600 text-white py-4 sticky top-0 z-50 shadow-md">
    <div class="max-w-6xl mx-auto px-6 flex justify-between items-center">
      <div class="flex items-center gap-3">
        <span class="text-4xl">🍿</span>
        <h1 class="text-3xl font-bold">Pipocas Doces</h1>
      </div>
      <nav class="hidden md:flex gap-8 text-lg">
        <a href="#produtos" class="hover:text-amber-200 transition">Produtos</a>
        <a href="#sobre" class="hover:text-amber-200 transition">Sobre</a>
        <a href="#contato" class="hover:text-amber-200 transition">Contato</a>
      </nav>
      <button onclick="window.location.href='#contato'" 
              class="bg-white text-amber-600 px-6 py-2 rounded-full font-semibold hover:bg-amber-100 transition">
        Peça Agora
      </button>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero-bg h-screen flex items-center text-white">
    <div class="max-w-6xl mx-auto px-6 text-center">
      <h2 class="text-6xl md:text-7xl font-bold mb-6">A pipoca doce<br>que todo mundo ama!</h2>
      <p class="text-2xl mb-8">Crocrante, doce e irresistível. Feita com carinho e muito sabor!</p>
      <button onclick="document.getElementById('produtos').scrollIntoView({behavior: 'smooth'})"
              class="bg-amber-500 hover:bg-amber-600 text-white text-xl px-10 py-4 rounded-full font-bold transition transform hover:scale-105">
        Ver Sabores
      </button>
    </div>
  </section>

  <!-- Produtos -->
  <section id="produtos" class="py-20 bg-white">
    <div class="max-w-6xl mx-auto px-6">
      <h2 class="text-5xl font-bold text-center mb-12 text-amber-700">Nossos Sabores</h2>
      
      <div class="grid md:grid-cols-3 gap-8">
        <!-- Card 1 -->
        <div class="bg-yellow-100 rounded-3xl overflow-hidden shadow-xl hover:scale-105 transition">
          <img src="https://images.unsplash.com/photo-1622484212850-5c9e2b2e8b0a?ixlib=rb-4.0.3&auto=format&fit=crop&q=80" class="w-full h-64 object-cover">
          <div class="p-6 text-center">
            <h3 class="text-2xl font-bold mb-2">Caramelo Crocante</h3>
            <p class="text-amber-700">R$ 18,90</p>
            <button class="mt-4 w-full bg-amber-600 text-white py-3 rounded-2xl hover:bg-amber-700">Adicionar</button>
          </div>
        </div>

        <!-- Card 2 -->
        <div class="bg-pink-100 rounded-3xl overflow-hidden shadow-xl hover:scale-105 transition">
          <img src="https://images.unsplash.com/photo-1615485737567-2c7f8c0c8b4f?ixlib=rb-4.0.3&auto=format&fit=crop&q=80" class="w-full h-64 object-cover">
          <div class="p-6 text-center">
            <h3 class="text-2xl font-bold mb-2">Chocolate Belga</h3>
            <p class="text-amber-700">R$ 22,90</p>
            <button class="mt-4 w-full bg-amber-600 text-white py-3 rounded-2xl hover:bg-amber-700">Adicionar</button>
          </div>
        </div>

        <!-- Card 3 -->
        <div class="bg-red-100 rounded-3xl overflow-hidden shadow-xl hover:scale-105 transition">
          <img src="https://images.unsplash.com/photo-1572492048431-4f8e9b5e5a4e?ixlib=rb-4.0.3&auto=format&fit=crop&q=80" class="w-full h-64 object-cover">
          <div class="p-6 text-center">
            <h3 class="text-2xl font-bold mb-2">Morango com Leite Ninho</h3>
            <p class="text-amber-700">R$ 20,90</p>
            <button class="mt-4 w-full bg-amber-600 text-white py-3 rounded-2xl hover:bg-amber-700">Adicionar</button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Promo -->
  <section class="bg-amber-600 py-16 text-white text-center">
    <div class="max-w-4xl mx-auto px-6">
      <h2 class="text-4xl font-bold mb-4">🔥 Promoção Especial</h2>
      <p class="text-2xl">Compre 1 pipoca grande e ganhe <strong>50% OFF</strong> na segunda!</p>
      <p class="mt-6 text-xl">Válido até o final da semana • Entrega rápida</p>
    </div>
  </section>

  <!-- Contato -->
  <section id="contato" class="py-20 bg-white">
    <div class="max-w-6xl mx-auto px-6 text-center">
      <h2 class="text-5xl font-bold mb-8 text-amber-700">Faça seu Pedido!</h2>
      <div class="max-w-md mx-auto bg-amber-50 p-10 rounded-3xl shadow-lg">
        <p class="text-2xl mb-6">📲 (11) 98765-4321</p>
        <button onclick="alert('Pedido iniciado! (Simulação)')" 
                class="w-full bg-green-600 text-white py-5 text-xl font-bold rounded-2xl hover:bg-green-700 transition">
          Pedir pelo WhatsApp
        </button>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-amber-800 text-white py-10">
    <div class="max-w-6xl mx-auto px-6 text-center">
      <p class="text-2xl">🍿 Pipocas Doces • Feito com amor e açúcar</p>
      <p class="mt-4">© 2026 - Todos os direitos reservados</p>
    </div>
  </footer>

</body>
</html>
