<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { API_ENDPOINTS } from '@/config/api' 

// const products = ref([])
const kalimatPromo = ref('') // ini akan menggantikan teks statis

onMounted(async () => {
  try {
    // const response = await axios.get(API_ENDPOINTS.products)
    // products.value = response.data.aaData
    const response = await axios.get('https://688a47b34c55d5c73955bd6a.mockapi.io/api/kalimat/kalimat')
    kalimatPromo.value = response.data[0]?.kalimat || 'Promo spesial menantimu!'
  } catch (error) {
    kalimatPromo.value = 'Gagal mengambil promo.' 
    console.error(error)
  }
})

</script>

<template>

      <!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>TokoKu - Toko Online</title>
  <!-- <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css" rel="stylesheet"> -->
</head>
<body style="background-color: #f8f9fa;">

  <!-- Header Top -->
  <div class="text-white px-4 py-2 small" style="background: #626F47;">
    <div class="row">
      <div class="col-6 text-start">
    <a href="#" class="text-white text-decoration-none me-3">Tentang kami</a>
    <a href="#" class="text-white text-decoration-none">Ikuti kami di <i class="bi bi-facebook"></i></a>
      </div>
      <div class="col-6 text-end">
    <a href="#" class="text-white text-decoration-none me-3">Bantuan</a>
    <a href="#" class="text-white text-decoration-none">Download TokoKu App <i class="bi bi-phone"></i></a>
      </div>
  </div>
  </div>
  

  <!-- Header Main -->
<div class="sticky-top-bar">
  <div class=" text-white py-3" style="background: #A4B465;">
    <div class="container d-flex justify-content-between align-items-center">
      <h1 class="h3 m-0 fw-bold">TokoKu <i class="bi bi-bag-fill"></i></h1>
      <form class="d-flex w-50">
        <input class="form-control me-2 fw-bold" type="search" placeholder="Cari produk..." aria-label="Search">
        <button class="btn btn-light fw-bold" type="submit">Cari</button>
      </form>
      <div class="d-flex align-items-center gap-3">
        <a href="#" class="text-white"><i class="bi bi-cart fs-4"></i></a>
        <a href="#" class="btn btn-outline-light">Masuk</a>
        <a href="#" class="btn btn-light">Daftar</a>
      </div>
    </div>
  </div>

  <!-- Navigation -->
  <nav class="navbar navbar-expand-lg navbar-dark" style="background: #A4B465;">
    <div class="container">
      <ul class="navbar-nav flex-row flex-wrap">
        <li class="nav-item dropdown me-3">
          <a class="nav-link dropdown-toggle text-white" href="#" role="button" data-bs-toggle="dropdown">Kategori</a>
          <ul class="dropdown-menu">
            <li><a class="dropdown-item" href="#">Fashion Wanita</a></li>
            <li><a class="dropdown-item" href="#">Elektronik</a></li>
            <li><a class="dropdown-item" href="#">Aksesoris</a></li>
          </ul>
        </li>
        <li class="nav-item me-3"><a class="nav-link text-white" href="#">Produk Terbaru</a></li>
        <li class="nav-item me-3"><a class="nav-link text-white" href="#">Promo</a></li>
        <li class="nav-item me-3"><a class="nav-link text-white" href="#">Best Seller</a></li>
        <li class="nav-item"><a class="nav-link text-white" href="#">Semua Produk</a></li>
      </ul>
    </div>
  </nav>
</div>
  
  <!-- Hero Banner -->
  <div class="position-relative" style="background: #F5ECD5; height: 400px;">
  <img src="https://s.yimg.com/lo/mysterio/api/9208E96481EB95162F8973B68E94CFBF01F02D9A346A0D5AC0CDCB45FEC32E55/subgraphmysterio/resizefill_w896_h504;quality_90;format_webp/https:%2F%2Fs.yimg.com%2Fos%2Fcreatr-uploaded-images%2F2025-07%2F561a4820-6264-11f0-b575-8b3e3bd0d596" class="w-100 h-100" style="object-fit: cover; opacity: 0.4;" />
  <div class="position-absolute top-50 start-50 translate-middle text-center text-dark">
    <h2 class="fw-bold display-6">Promo Spesial di TokoKu<i class="bi bi-bag-fill"></i>!</h2>
    <p class="mb-3 fw-light fs-4">{{ kalimatPromo }}</p>
    <a href="#produk" class="btn" style="background: #626F47;color: #F5ECD5;">Lihat Produk</a>
  </div>
</div>


  

  <!-- Kategori Ikon -->
  <div class="container text-center py-4">
    <div class="row row-cols-3 row-cols-md-6 g-4">
      <div class="col">
        <div>
          <i class="bi bi-person-fill fs-2 text-dark"></i>
          <div>Fashion Pria</div>
        </div>  
      </div>
      <div class="col">
        <i class="bi bi-person-fill fs-2 text-danger"></i>
        <div>Fashion Wanita</div>
      </div>
      <div class="col">
        <i class="bi bi-bag-fill fs-2 text-success"></i>
        <div>Tas</div>
      </div>
      <div class="col">
        <i class="bi bi-phone fs-2 text-warning"></i>
        <div>Gadget</div>
      </div>
      <div class="col">
        <i class="bi bi-smartwatch fs-2 text-info"></i>
        <div>Aksesoris</div>
      </div>
      <div class="col">
        <i class="bi bi-cart-check fs-2 text-secondary"></i>
        <div>Semua</div>
      </div>
    </div>
  </div>

  <!-- Kartu Promo -->

  <div class="container py-4">
  <h4 class="fw-bold mb-4">Promo Spesial Untukmu</h4>
  <div class="row row-cols-1 row-cols-md-2 row-cols-lg-4 g-4">
    
    <!-- Promo 1 -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm">
        <img src="https://image.made-in-china.com/2f0j00nyDcTfNzrOql/Summer-Formal-High-End-Fashion-Straight-Western-Pants-Casual-Comfortable-Trousers-for-Women.webp" class="card-img-top" alt="Promo 1">
        <div class="card-body">
          <span class="badge bg-danger mb-2">Diskon 50%</span>
          <h6 class="card-title">Fashion Wanita</h6>
          <p class="small text-muted">Diskon besar untuk koleksi terbaru.</p>
          <a href="#" class="btn btn-sm btn-outline-danger">Lihat Promo</a>
        </div>
      </div>
    </div>

    <!-- Promo 2 -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm">
        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQrvuJykUsLHDksJQS3BpCYTpzHY1ZKYeM5aQ&s" class="card-img-top" alt="Promo 2">
        <div class="card-body">
          <span class="badge bg-warning text-dark mb-2">Flash Sale</span>
          <h6 class="card-title">Elektronik Terbaru</h6>
          <p class="small text-muted">Harga miring hanya hari ini!</p>
          <a href="#" class="btn btn-sm btn-outline-warning text-dark">Cek Sekarang</a>
        </div>
      </div>
    </div>

    <!-- Promo 3 -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm">
        <img src="https://img.lazcdn.com/g/p/52bf21765c23ed3e7b3beae92fcc0ea5.jpg_720x720q80.jpg" class="card-img-top" alt="Promo 3">
        <div class="card-body">
          <span class="badge bg-success mb-2">Buy 1 Get 1</span>
          <h6 class="card-title">Tas & Aksesoris</h6>
          <p class="small text-muted">Beli 1 gratis 1, stok terbatas!</p>
          <a href="#" class="btn btn-sm btn-outline-success">Ambil Promo</a>
        </div>
      </div>
    </div>

    <!-- Promo 4 -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm">
        <img src="https://down-id.img.susercontent.com/file/id-11134207-7ra0l-mbv10a8t2vpw21" class="card-img-top" alt="Promo 4">
        <div class="card-body">
          <span class="badge bg-primary mb-2">Hot Item</span>
          <h6 class="card-title">Smartwatch Series X</h6>
          <p class="small text-muted">Gadget canggih untuk gaya hidup aktif.</p>
          <a href="#" class="btn btn-sm btn-primary">Lihat Detail</a>
        </div>
      </div>
    </div>

  </div>
</div>  

<div class="container my-4">
  <div class="row">
    <!-- Slider di kiri -->
    <div class="col-md-8">
      <div id="iklanSlider" class="carousel slide" data-bs-ride="carousel">
        <div class="carousel-inner rounded shadow">
          <div class="carousel-item active">
            <img src="https://elizabeth.co.id/wp-content/uploads/2024/08/1920x1080-article-3-1024x576.webp" class="d-block w-100" alt="Iklan 1">
          </div>
          <div class="carousel-item">
            <img src="https://awsimages.detik.net.id/visual/2023/12/02/transmart-full-day-sale-8_169.jpeg?w=650" class="d-block w-100" alt="Iklan 2">
          </div>
          <div class="carousel-item">
            <img src="https://awsimages.detik.net.id/community/media/visual/2023/04/18/transmart-diskon-baju-lebaran_169.jpeg?w=620" class="d-block w-100" alt="Iklan 3">
          </div>
        </div>
        <button class="carousel-control-prev" type="button" data-bs-target="#iklanSlider" data-bs-slide="prev">
          <span class="carousel-control-prev-icon"></span>
          <span class="visually-hidden">Sebelumnya</span>
        </button>
        <button class="carousel-control-next" type="button" data-bs-target="#iklanSlider" data-bs-slide="next">
          <span class="carousel-control-next-icon"></span>
          <span class="visually-hidden">Berikutnya</span>
        </button>
      </div>
    </div>

    <!-- Dua gambar promo di kanan -->
    <div class="col-md-4 d-flex flex-column gap-3">
      <img src="https://asset-2.tstatic.net/style/foto/bank/images/promo-baju-lebaran-2019-matahari.jpg" class="img-fluid rounded shadow" alt="Iklan Kecil 1">
      <img src="https://www.static-src.com/siva/asset/08_2024/SemuaPromoBan10.jpeg" class="img-fluid rounded shadow" alt="Iklan Kecil 2">
    </div>
  </div>
</div>

<!-- Produk Section -->
  <div class="container py-4">
    <h4 class="mb-3 fw-bold">Produk Unggulan</h4>
    <div class="row row-cols-1 row-cols-sm-2 row-cols-md-4 g-4">
      <div class="col">
        <div class="card h-100 shadow-sm">
          <img src="https://media.very.co.uk/i/very/VWH86_SQ1_0000000004_BLACK_SLf?$pdp_300x400_x2$&fmt=jpg" height="300" class="card-img-top" alt="Produk 1">
          <div class="card-body text-center">
            <span class="badge bg-warning text-dark mb-2">Promo</span>
            <h6 class="card-title">Samsung S24 Ultra</h6>
            <p class="text-muted small">Rp17.999.000</p>
            <a href="#" class="btn btn-sm btn-outline-primary">Beli</a>
          </div>
        </div>
      </div>
      <!-- Tambahkan produk lain (copy blok card) -->
       <div class="col">
        <div class="card h-100 shadow-sm">
          <img src="https://ecentioofficial.com/cdn/shop/files/ET0201E00501_4988286a-6c13-4e44-beb0-009d927ca0d9.jpg?v=1716865723&width=1445" height="300" class="card-img-top" alt="Produk 1">
          <div class="card-body text-center">
            <span class="badge bg-warning text-dark mb-2">Promo</span>
            <h6 class="card-title">Ecentio Blender Portable</h6>
            <p class="text-muted small">Rp350.000</p>
            <a href="#" class="btn btn-sm btn-outline-primary">Beli</a>
          </div>
        </div>
      </div>

      <div class="col">
        <div class="card h-100 shadow-sm">
          <img src="https://unitagstore.com/wp-content/uploads/2024/12/2f6f5253-6937-487f-8113-54ee879328fd.jpg.webp" height="300" class="card-img-top" alt="Produk 1">
          <div class="card-body text-center">
            <span class="badge bg-warning text-dark mb-2">Promo</span>
            <h6 class="card-title">Tas Selempang Waterproof</h6>
            <p class="text-muted small">Rp150.000</p>
            <a href="#" class="btn btn-sm btn-outline-primary">Beli</a>
          </div>
        </div>
      </div>

      <div class="col">
        <div class="card h-100 shadow-sm">
          <img src="https://down-id.img.susercontent.com/file/id-11134207-7r98r-lt8bl77dm0250d" height="300" class="card-img-top" alt="Produk 1">
          <div class="card-body text-center">
            <span class="badge bg-warning text-dark mb-2">Promo</span>
            <h6 class="card-title">NUEVO - Putih Silver</h6>
            <p class="text-muted small">Rp161.650</p>
            <a href="#" class="btn btn-sm btn-outline-primary">Beli</a>
          </div>
        </div>
      </div>

    </div>
  </div>  

<!-- Section Keunggulan -->
<div class="container my-5">
  <div class="row text-center">

    <!-- Fitur 1 -->
    <div class="col-md-4">
      <img src="https://cdn-icons-png.flaticon.com/512/3523/3523063.png" alt="Transparan" width="100" class="mb-3">
      <h6 class="fw-bold text-success">Transparan</h6>
      <p class="text-muted small">Pembayaran Anda baru diteruskan ke penjual setelah barang Anda terima</p>
    </div>

    <!-- Fitur 2 -->
    <div class="col-md-4">
      <img src="https://cdn-icons-png.flaticon.com/512/3064/3064197.png" alt="Aman" width="100" class="mb-3">
      <h6 class="fw-bold text-success">Aman</h6>
      <p class="text-muted small">Bandingkan review untuk berbagai online shop terpercaya se-Indonesia</p>
    </div>

    <!-- Fitur 3 -->
    <div class="col-md-4">
      <img src="https://cdn-icons-png.flaticon.com/512/2920/2920257.png" alt="Escrow" width="100" class="mb-3">
      <h6 class="fw-bold text-success">Fasilitas Escrow Gratis</h6>
      <p class="text-muted small">Fasilitas Escrow (Rekening Bersama) Tokoku tidak dikenakan biaya tambahan</p>
    </div>

  </div>
</div>



  

  <!-- Footer -->
  <footer class="pt-5 pb-3 mt-5" style="background: #F5ECD5; color: #626F47;">
  <div class="container">
    <div class="row">

      <!-- Kolom 1: Logo / Deskripsi -->
      <div class="col-md-4 mb-4">
        <h5 class="fw-bold">TokoKu <i class="bi bi-bag-fill"></i></h5>
        <p class="small">Tempat belanja online terpercaya, murah, dan lengkap. Dapatkan produk terbaik setiap hari.</p>
      </div>

      <!-- Kolom 2: Navigasi -->
      <div class="col-md-4 mb-4">
        <h6 class="fw-bold">Navigasi</h6>
        <ul class="list-unstyled small">
          <li><a href="/" style="color: #626F47;" class="text-decoration-none">Beranda</a></li>
          <li><a href="/produk" style="color: #626F47;" class="text-decoration-none">Produk</a></li>
          <li><a href="/promo" style="color: #626F47;" class="text-decoration-none">Promo</a></li>
          <li><a href="/kontak" style="color: #626F47;" class="text-decoration-none">Kontak Kami</a></li>
        </ul>
      </div>

      <!-- Kolom 3: Kontak -->
      <div class="col-md-4 mb-4">
        <h6 class="fw-bold">Kontak Kami</h6>
        <p class="small mb-1"><i class="bi bi-geo-alt-fill me-2"></i>Jl. Raya Darmo II No. 21, Surabaya</p>
        <p class="small mb-1"><i class="bi bi-telephone-fill me-2"></i>+62 812-3456-7890</p>
        <p class="small mb-3"><i class="bi bi-envelope-fill me-2"></i>support@tokoku.com</p>
        <div>
          <a href="#" class="text-white me-3"><i class="bi bi-facebook"></i></a>
          <a href="#" class="text-white me-3"><i class="bi bi-instagram"></i></a>
          <a href="#" class="text-white"><i class="bi bi-twitter-x"></i></a>
        </div>
      </div>

    </div>

    <hr class="border-light">
    <div class="text-center small text-muted">
      &copy; 2025 TokoKu. All rights reserved.
    </div>
  </div>
</footer>


</body>
</html>


</template>
<style scoped>
.sticky-top-bar {
  position: sticky;
  box-shadow:3pt 3pt 3pt grey;
  top: 0;
  z-index: 1030; /* lebih tinggi dari konten biasa */
}
.nav-item {
  
  transition: background 0.5s;
}
.nav-item:hover {
  background: #626F47;
  border-radius: 2pt;
  color: white;
  /* font-weight: bold; */
}

</style>