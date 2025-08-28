[Uploading jekzstore.html…]()
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jekz Store</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: #f9fafb;
      color: #ffffff;
    }
    header {
      background: linear-gradient(135deg, #e546b0, #f63bd7);
      color: white;
      padding: 2rem;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2.5rem;
    }
    nav {
      background: #fefefe;
      display: flex;
      justify-content: center;
      gap: 2rem;
      padding: 1rem;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    nav a {
      text-decoration: none;
      color: #ff00f2;
      font-weight: 500;
      transition: 0.3s;
    }
    nav a:hover {
      color: #f657d1;
    }
    section {
      padding: 3rem 1rem;
      max-width: 900px;
      margin: auto;
    }
    
    .card {
      background: rgb(255, 60, 206);
      padding: 2rem;
      border-radius: 1rem;
      box-shadow: 0 4px 10px rgba(0,0,0,0.05);
      transition: transform 0.3s;
    }
    .card:hover {
      transform: translateY(-5px);
    }
    footer {
      text-align: center;
      padding: 2rem;
      background: #ff5af1;
      margin-top: 2rem;
    }
       .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

          .products {
            padding: 2rem 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 3rem;
            color: #1f2937;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-bottom: 4rem;
        }

        .product-card {
            background: white;
            border-radius: 16px;
            padding: 1.5rem;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            border: 1px solid #e5e7eb;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 16px 48px rgba(0, 0, 0, 0.15);
        }

        .product-image {
            width: 100%;
            height: 200px;
            border-radius: 12px;
            overflow: hidden;
            margin-bottom: 1rem;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s ease;
        }

        .product-card:hover .product-image img {
            transform: scale(1.05);
        }

        .product-title {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: #1f2937;
        }

        .product-description {
            color: #6b7280;
            margin-bottom: 1rem;
            line-height: 1.5;
        }

        .product-price {
            font-size: 1.5rem;
            font-weight: 700;
            color: hsl(331, 91%, 60%);
            margin-bottom: 1rem;
        }

        .buy-button {
            background: linear-gradient(135deg, #e546b3, #ed3bf6 100%);
            color: white;
            border: none;
            padding: 0.75rem 2rem;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            width: 100%;
            font-size: 1rem;
        }

        .buy-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(16, 185, 129, 0.3);
        }
    #welcome-screen {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      background-color: white;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      z-index: 9999999;
      transition: opacity 1s ease;
    }

    #welcome-screen.fade-out {
      opacity: 0;
      pointer-events: none;
    }

    .welcome-text {
      font-family: 'Poppins', sans-serif;
      font-weight: 800;
      font-size: clamp(2rem, 6vw, 4rem); /* Responsive size */
      background: linear-gradient(90deg, #ff00e1, #ff00ea);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      animation: glow 1.5s infinite ease-in-out;
      text-align: center;
      margin-bottom: 20px;
    }

    @keyframes glow {
      0% {
        text-shadow: 0 0 10px rgba(255, 0, 195, 0.4), 0 0 20px rgba(255, 0, 247, 0.2);
      }
      50% {
        text-shadow: 0 0 20px rgba(255, 0, 200, 0.9), 0 0 40px rgba(255, 0, 225, 0.7);
      }
      100% {
        text-shadow: 0 0 10px rgba(255, 0, 200, 0.4), 0 0 20px rgba(255, 0, 208, 0.2);
      }
    }

 
    .loading-bar-container {
      width: 200px;
      height: 5px;
      background-color: #e0e0e0;
      border-radius: 5px;
      overflow: hidden;
    }

    .loading-bar {
      height: 100%;
      width: 0;
      background: linear-gradient(90deg, #ff00ea, #ff00c8);
      animation: load 2s forwards;
    }

    @keyframes load {
      from { width: 0; }
      to { width: 100%; }
    }

    #main-content {
      display: none;
      padding: 20px;
      font-family: 'Poppins', sans-serif;
    }
    
  </style>
</head>
<body>
 
 <div id="welcome-screen">
    <div class="welcome-text">Selamat Datang<br>Jekz Store</div>
    <div class="loading-bar-container">
      <div class="loading-bar"></div>
    </div>
  </div>
  
  <header>
    <h1>Selamat Datang</h1>
    <p>Jekz Store menyediakan makanan yang enak diperut</p>
  </header>

  </nav>

  <section>
    <div class="card">
      <h2>Jekz Store</h2>
      <p>Solusinya perut kosong.</p>
    </div>
  </section>

   <section id="products" class="products">
        <div class="container">
            <h2 class="section-title">Produk Kami</h2>
            <div class="products-grid">
            </div>

                <!-- Product 1: Keripik Ubi -->
                <div class="product-card" data-product="Chiakisato">
                    <div class="product-image">
                        <img src="c:\Users\ASUS\Downloads\Keripik-Ubi-Ungu.webp" alt="Keripik-Ubi-Ungu" onerror="this.src='c:\Users\ASUS\Downloads\Keripik-Ubi-Ungu.webp'">
                    </div>
                    <h3 class="product-title">Chiakisato</h3>
                    <p class="product-description">Kripik ubi yang enak renyah dan manis </p>
                    <div class="product-price">Rp 8.000</div>
                    <button class="buy-button" onclick="buyProduct('Chiakisato')">Beli Sekarang</button>
                </div>

                <!-- Product 2: Salad Buah -->
                <div class="product-card" data-product="Salad Buah Freshfish">
                    <div class="product-image">
                        <img src="c:\Users\ASUS\Downloads\Keripik-Ubi-Ungu.webp" alt="Keripik-Ubi-Ungu" onerror="this.src='c:\Users\ASUS\Downloads\Keripik-Ubi-Ungu.webp'">
                    </div>
                    <h3 class="product-title">Salad buah freshfish</h3>
                    <p class="product-description"> Buah buahan yang fresh sehingga dapat dimakan kapan saja dimana saja dan rasa yang enak dan segar </p>.</p>
                    <div class="product-price">Rp 15.000</div>
                    <button class="buy-button" onclick="buyProduct('Salad Buah Freshfish')">Beli Sekarang</button>
                </div>

                <!-- Product 3:Rice Bowl -->
                <div class="product-card" data-product="Rice Bowl">
                    <div class="product-image">
                        <img src="c:\Users\ASUS\Downloads\Rice-Bowl-Hindangan-Praktis-Kaya-Nutrisi-yang-Menggugah-Selera.jpg.webp" alt="Rice-Bowl-Hindangan-Praktis-Kaya-Nutrisi-yang-Menggugah-Selera" onerror="this.src='c:\Users\ASUS\Downloads\Rice-Bowl-Hindangan-Praktis-Kaya-Nutrisi-yang-Menggugah-Selera.jpg.webp'">
                    </div>
                    <h3 class="product-title">Rice Bowl</h3>
                    <p class="product-description"> Rice bowl dengan makanan siap saji yang nikmat .</p>
                    <div class="product-price">Rp 20.000</div>
                    <button class="buy-button" onclick="buyProduct('Rice Bowl')">Beli Sekarang</button>
                </div>

                <!-- Product 4: Makaroni -->
                <div class="product-card" data-product="Makaroni Pedas">
                    <div class="product-image">
                        <img src="c:\Users\ASUS\Downloads\Makaroni-Pedas.jpg" alt="Makaroni-Pedas" onerror="this.src='c:\Users\ASUS\Downloads\Makaroni-Pedas.jpg'">
                    </div>
                    <h3 class="product-title">Makaroni pedas </h3>
                    <p class="product-description">Makaroni pedas, cemilan gurih dengan sensasi pedas yang nendang! .</p>
                    <div class="product-price">Rp 10.000</div>
                    <button class="buy-button" onclick="buyProduct('Makaroni Pedas')">Beli Sekarang</button>
                </div>

                <!-- Product 5: Cincau -->
                <div class="product-card" data-product="sieunchau">
                    <div class="product-image">
                        <img src="c:\Users\ASUS\Downloads\Es-Cincau.jpg" alt="Es-Cincau" onerror="this.src='c:\Users\ASUS\Downloads\Es-Cincau.jpg'">
                    </div>
                    <h3 class="product-title">Cincau sieunchau</h3>
                    <p class="product-description">Minuman cincau  dengan bahan alami dan rasa yang tidak perlu diragukan.</p>
                    <div class="product-price">Rp 10.000</div>
                    <button class="buy-button" onclick="buyProduct('sieunchau')">Beli Sekarang</button>

                <!-- Product 6: Kripik Tempe -->
                <div class="product-card" data-product="Kripeja">
                    <div class="product-image">
                        <img src="c:\Users\ASUS\Downloads\keripik-tempe.jpg" alt="keripik-tempe" onerror="this.src='c:\Users\ASUS\Downloads\keripik-tempe.jpg'">
                    </div>
                    <h3 class="product-title">Kripeja</h3>
                    <p class="product-description">Kripik tempe ddengan rasa yang menggoda dan berbasis bahan makanan dari indonesia yaitu tempe.</p>
                    <div class="product-price">Rp 9.000</div>
                    <button class="buy-button" onclick="buyProduct('Kripeja')">Beli Sekarang</button>
                </div>
            </div>
        </div>
    </section>

  <footer>
    <p>&copy; Jekz Coperration. All rights reserved.</p>
  </footer>
  
      <script>
        function buyProduct(productName) {
          
            const message = `Halo, saya ingin membeli produk ini: ${encodeURIComponent(productName)}`;
            
           
            const phoneNumber = '6282256654536';
            
         
            window.open(`https://wa.me/${phoneNumber}?text=${message}`, '_blank');
        }
    
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    targetElement.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Efek hover pada product cards
        const productCards = document.querySelectorAll('.product-card');
        productCards.forEach(card => {
            card.addEventListener('mouseenter', () => {
                card.style.transform = 'translateY(-5px)';
            });
            
            card.addEventListener('mouseleave', () => {
                card.style.transform = 'translateY(0)';
            });
        });
    </script>
    <!-- Elfsight Background Music |  -->
<script src="https://elfsightcdn.com/platform.js" async></script>
<div class="elfsight-app-90a8272a-8ea7-4dfd-96df-a2e4d8bb9ec0" data-elfsight-app-lazy></div>
 
<script>
  const welcomeScreen = document.getElementById("welcome-screen");
  const mainContent = document.getElementById("main-content");
  const loadingBar = document.querySelector(".loading-bar");



  if (!sessionStorage.getItem("welcomeShown")) {
    loadingBar.addEventListener("animationend", () => {
   
      welcomeScreen.classList.add("fade-out");

     
      setTimeout(() => {
        welcomeScreen.style.display = "none";
        mainContent.style.display = "block";
      }, 1000);
   
      sessionStorage.setItem("welcomeShown", "true");
    });
  } else {
   
    welcomeScreen.style.display = "none";
    mainContent.style.display = "block";
  }
</script>

</body>
</html>
  
  
</body>
</html>
