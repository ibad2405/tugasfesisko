<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { API_ENDPOINTS } from '@/config/api' 

const products = ref([])

onMounted(async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.products)
    products.value = response.data.aaData
  } catch (error) {
    console.error('Gagal mengambil data produk:', error)
  }
})

</script>

<template>

      <div class="container-fluid shadow-sm" id="utama">
    <nav class="navbar navbar-expand-lg navbar-light" >
      <div class="container-fluid" id="atas">
        <!-- Logo -->
        <a class="navbar-brand fw-bold fs-4" href="#" style="color: #F5F0CD ">TokoKu</a>

        <div class="container">
  <div class="row justify-content-center">
    <div class="col-md-6">
      <div class="search-container">
        <input type="text" class="form-control search-input" placeholder="Cari sesuatu...">
        <i class="fas fa-search search-icon"></i>
      </div>
    </div>
  </div>
</div>


        <!-- Navbar links -->
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto mb-2 mb-lg-0">
            <li class="nav-item">
              <a class="nav-link active" aria-current="page" href="#">Beranda</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">Produk</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">Tentang</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">Kontak</a>
            </li>
            <li class="nav-item">
              <a class="btn btn-outline-primary ms-lg-3" href="#"><i class="bi bi-cart"></i></a>
            </li>
          </ul>
        </div>
      </div>
    </nav>

  </div>

  <div id="carouselExampleControls" class="carousel slide" data-bs-ride="carousel">
  <div class="carousel-inner">
    <div class="carousel-item active">
      <img src="https://blog.delivered.co.kr/wp-content/uploads/2025/02/featured-korean-bags.jpg" class="d-block w-100" alt="slider1">
    </div>
    <div class="carousel-item">
      <img src="https://sistemtoko.com/img/user/demo/product/xyizsc-12hbwe-img-7106-jpg-jpg.JPG" class="d-block w-100" alt="slider2">
    </div>
    <div class="carousel-item">
      <img src="https://png.pngtree.com/background/20250214/original/pngtree-body-scrub-with-lavender-soaps-picture-image_13048325.jpg" class="d-block w-100" alt="slider3">
    </div>
  </div>
  <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleControls" data-bs-slide="prev">
    <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Previous</span>
  </button>
  <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleControls" data-bs-slide="next">
    <span class="carousel-control-next-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Next</span>
  </button>
</div>

<div class="bg-light p-3 border mb-4 rounded mt-4">
  <nav style="--bs-breadcrumb-divider: '/';" aria-label="breadcrumb">
    <ol class="breadcrumb mb-0">
      <li class="breadcrumb-item"><a href="#" style="text-decoration: none;">Home</a></li>
      <li class="breadcrumb-item active" aria-current="page">Products</li>
    </ol>
  </nav>
</div>

<div class="container mt-4">
    <div class="row row-cols-1 row-cols-md-3 g-4">
      <div class="col" v-for="product in products.slice(0, 26)" :key="product.id">
        <div class="card h-100">
          <img :src="product.photo" class="card-img-top" :alt="product.name">
          <div class="card-body text-center">
            <h5 class="card-title">{{ product.name }}</h5>
            <p class="card-text">
              Stok: {{ product.stock }}<br>
              Harga: Rp{{ product.price || '0' }}<br>
              <button class="btn btn-primary w-50 mx-auto d-block mt-4">
              <i class="bi bi-cart"></i> Checkout 
              </button>
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>


  <footer class="bg-dark text-white pt-4 pb-2 mt-5">
  <div class="container">
    <div class="row">
      <!-- Brand Info -->
      <div class="col-md-4 mb-3 text-center">
        <h5>TokoKu</h5>
        <p>Belanja mudah, cepat, dan terpercaya hanya di TokoKu.</p>
      </div>

      <!-- Links -->
      <div class="col-md-4 mb-3 text-center">
        <h6>Menu</h6>
        <ul class="list-unstyled">
          <li><a href="#" class="text-white text-decoration-none">Home</a></li>
          <li><a href="#" class="text-white text-decoration-none">Produk</a></li>
          <li><a href="#" class="text-white text-decoration-none">Tentang Kami</a></li>
          <li><a href="#" class="text-white text-decoration-none">Kontak</a></li>
        </ul>
      </div>

      <!-- Social Media -->
      <div class="col-md-4 mb-3 text-center">
        <h6>Ikuti Kami</h6>
        <a href="#" class="text-white me-2"><i class="bi bi-facebook"></i></a>
        <a href="#" class="text-white me-2"><i class="bi bi-instagram"></i></a>
        <a href="#" class="text-white"><i class="bi bi-youtube"></i></a>
      </div>
    </div>

    
  </div>
  <hr class="border-secondary" />
    <p class="text-center" style="color:white">&copy; 2025 TokoKu. All rights reserved.</p>
</footer>


</template>
<style scoped>
#utama {
  height: 100pt;
  line-height:80pt;
  background: #3674B5;
}
#navbarNav ul li a {
  color: #F5F0CD;
}
.carousel {
  max-width: 100%;
  margin: auto;
}
.carousel-inner img {
  max-height: 400pt;
  object-fit: cover;
}
</style>