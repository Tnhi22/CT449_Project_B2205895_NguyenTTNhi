<template>
  <div class="home-page">
    <LoadingSpinner :show="loading" />
    <div class="container py-5">
      <div class="row">
        <div class="col-md-8 mx-auto text-center">
          <h1 class="display-4 mb-4">
            Chào mừng đến với thư viện sách trực tuyến
          </h1>
          <!-- GIỚI THIỆU VỀ CHÚNG TÔI -->
          <div class="about-section mt-5">
            <h2 class="mb-4">Giới thiệu về chúng tôi</h2>
            <p class="mb-4 text-muted">
              Thư viện trực tuyến cung cấp hàng ngàn đầu sách chất lượng, là nơi
              giúp bạn dễ dàng tiếp cận tri thức mọi lúc, mọi nơi.
            </p>

            <!-- SLIDER 3 ẢNH -->
            <div
              id="aboutCarousel"
              class="carousel slide"
              data-bs-ride="carousel"
            >
              <div class="carousel-inner rounded shadow">
                <!-- Ảnh 1 -->
                <div class="carousel-item active">
                  <img
                    src="https://images.unsplash.com/photo-1521587760476-6c12a4b040da"
                    class="d-block w-100"
                    height="350"
                  />
                </div>

                <!-- Ảnh 2 -->
                <div class="carousel-item">
                  <img
                    src="https://images.unsplash.com/photo-1519681393784-d120267933ba"
                    class="d-block w-100"
                    height="350"
                  />
                </div>

                <!-- Ảnh 3 -->
                <div class="carousel-item">
                  <img
                    src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac"
                    class="d-block w-100"
                    height="350"
                  />
                </div>
              </div>

              <!-- Nút chuyển trái/phải -->
              <button
                class="carousel-control-prev"
                type="button"
                data-bs-target="#aboutCarousel"
                data-bs-slide="prev"
              >
                <span class="carousel-control-prev-icon"></span>
              </button>
              <button
                class="carousel-control-next"
                type="button"
                data-bs-target="#aboutCarousel"
                data-bs-slide="next"
              >
                <span class="carousel-control-next-icon"></span>
              </button>
            </div>
          </div>
          <p class="lead mb-5">
            Mỗi cuốn sách là một thế giới đang chờ bạn khám phá
          </p>

          <!-- Thống kê -->
          <div class="row mb-5">
            <div class="col-md-3" v-for="(stat, i) in stats" :key="i">
              <div class="card mb-3 stat-card">
                <div class="card-body">
                  <h3 class="card-title" :class="stat.color">
                    {{ stat.value }}
                  </h3>
                  <p class="card-text">{{ stat.label }}</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Hướng dẫn -->
          <div class="guide-section mb-5">
            <h2 class="mb-4">Chức năng của thư viện</h2>
            <div class="row">
              <div class="col-md-6 mb-4">
                <div class="card h-100 guide-card">
                  <div class="card-body">
                    <h5 class="card-title">
                      <i class="fas fa-search"></i> Tìm sách
                    </h5>
                    <p class="card-text">
                      Tìm sách nhanh chóng theo tên, mã, nhà xuất bản hoặc tác
                      giả
                    </p>
                  </div>
                </div>
              </div>

              <div class="col-md-6 mb-4">
                <div class="card h-100 guide-card">
                  <div class="card-body">
                    <h5 class="card-title">
                      <i class="fas fa-book"></i> Mượn sách
                    </h5>
                    <p class="card-text">
                      Đặt sách nhanh chóng – kiểm tra trạng thái duyệt mọi lúc,
                      mọi nơi
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, computed } from "vue";
import { useStore } from "vuex";
import LoadingSpinner from "@/components/LoadingSpinner.vue";

export default {
  name: "HomePage",
  components: { LoadingSpinner },

  setup() {
    const store = useStore();

    // Các thống kê đưa vào 1 mảng để code gọn
    const stats = computed(() => [
      {
        label: "Số lượng sách",
        value: store.getters["book/allBooks"].length,
        color: "text-success",
      },
      {
        label: "Số nhà xuất bản",
        value: store.getters["publisher/allPublishers"].length,
        color: "text-warning",
      },
      {
        label: "Số tác giả",
        value: store.getters["author/allAuthors"].length,
        color: "text-primary",
      },
      {
        label: "Sách đã mượn",
        value: store.getters["borrow/borrowHistory"].filter(
          (i) => i.trangThai === "Đã duyệt"
        ).length,
        color: "text-danger",
      },
    ]);

    onMounted(async () => {
      await Promise.all([
        store.dispatch("book/fetchBooks"),
        store.dispatch("publisher/fetchPublishers"),
        store.dispatch("borrow/fetchBorrowHistory"),
        store.dispatch("author/fetchAuthors"),
      ]);
    });

    return { stats };
  },
};
</script>

<style scoped>
.card {
  background: white;
  border-radius: 12px;
  border: 1px solid #c8e6c9;
  box-shadow: 0 4px 12px rgba(76, 175, 80, 0.06);
  transition: all 0.3s ease;
}
.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 8px 20px rgba(76, 175, 80, 0.25);
}

.guide-section .card-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #388e3c;
}
.guide-section .fas {
  margin-right: 8px;
  color: #2e7d32;
}

.about-section img {
  object-fit: cover;
}

/* Làm đẹp nút chuyển slide */
.carousel-control-prev-icon,
.carousel-control-next-icon {
  filter: invert(1);
}
</style>
