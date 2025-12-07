<template>
  <div class="book-list">
    <LoadingSpinner :show="loading" />

    <h2>Danh sách sách</h2>

    <div
      v-if="error"
      class="alert alert-danger alert-dismissible fade show"
      role="alert"
    >
      {{ error }}
      <button type="button" class="btn-close" @click="clearError"></button>
    </div>

    <!-- Confirmation Modal. -->
    <div class="modal" tabindex="-1" :class="{ 'd-block': showConfirmModal }">
      <div class="modal-dialog">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title">Xác nhận mượn sách</h5>
            <button
              type="button"
              class="btn-close"
              @click="closeConfirmModal"
            ></button>
          </div>
          <div class="modal-body">
            <p>Bạn muốn mượn '{{ selectedBook?.tenSach }}'?</p>
          </div>
          <div class="modal-footer">
            <button
              type="button"
              class="btn btn-secondary"
              @click="closeConfirmModal"
            >
              Hủy
            </button>
            <button
              type="button"
              class="btn btn-primary"
              @click="handleConfirmBorrow"
              :disabled="loading"
            >
              {{ loading ? "Đang xử lý..." : "Mượn sách" }}
            </button>
          </div>
        </div>
      </div>
    </div>
    <div class="modal-backdrop fade show" v-if="showConfirmModal"></div>

    <!-- Tìm kiếm -->
    <div class="row mb-4">
      <div class="col-md-6">
        <div class="input-group">
          <input
            type="text"
            class="form-control"
            v-model="searchTerm"
            placeholder="Tìm kiếm theo tên sách, mã sách, tên NXB, tên tác giả"
          />
          <span class="input-group-text">
            <i class="fas fa-search"></i>
          </span>
        </div>
      </div>
    </div>

    <!-- Danh sách sách -->
    <div class="row row-cols-1 row-cols-sm-2 row-cols-md-3 row-cols-lg-4 g-4">
      <div class="col" v-for="book in books" :key="book._id">
        <div class="card h-100 book-card">
          <!-- ẢNH BÌA -->
          <div class="card-img-container">
            <img
              :src="getBookImage(book)"
              class="card-img-top"
              alt="Book cover"
              @error="handleImageError"
            />
          </div>

          <!-- THÔNG TIN SÁCH -->
          <div class="card-body p-3">
            <h6 class="card-title">{{ book.tenSach }}</h6>
            <p class="card-text small mb-1">
              <span class="text-muted">{{ book.maSach }}</span>
            </p>
            <p class="card-text small mb-1">
              <strong>NXB:</strong> {{ book.maNXB?.tenNXB || "N/A" }}
            </p>
            <p class="card-text small mb-1">
              <strong>Năm:</strong> {{ book.namXuatBan }}
            </p>
            <p class="card-text small mb-1">
              <strong>Tác giả:</strong>
              {{ book.maTacGia?.tenTacGia || "Chưa có" }}
            </p>
            <p class="card-text small mb-1">
              <strong>Nguồn:</strong> {{ book.nguonGoc }}
            </p>
            <p class="card-text small mb-2">
              <strong>Còn:</strong>
              <span
                :class="{
                  'text-danger fw-bold': book.soQuyen === 0,
                  'text-warning fw-bold': book.soQuyen > 0 && book.soQuyen < 3,
                  'text-success': book.soQuyen >= 3,
                }"
              >
                {{ book.soQuyen }}
              </span>
              <br />
              <small class="text-muted status-text" v-if="book.soQuyen < 3">
                {{ book.soQuyen === 0 ? "Hết sách" : "Sắp hết" }}
              </small>
            </p>
          </div>

          <div class="card-footer p-3">
            <button
              class="btn btn-primary btn-sm w-100"
              @click="borrowBook(book._id)"
              :disabled="book.soQuyen === 0 || loading"
            >
              {{ loading ? "Đang xử lý..." : "Mượn sách" }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, computed, getCurrentInstance } from "vue";
import { useStore } from "vuex";
import LoadingSpinner from "@/components/LoadingSpinner.vue";

export default {
  name: "BookList",
  components: { LoadingSpinner },
  setup() {
    const { proxy } = getCurrentInstance();
    const error = ref(null);
    const loading = ref(false);
    const searchTerm = ref("");
    const selectedBook = ref(null);
    const selectedBookId = ref(null);
    const showConfirmModal = ref(false);
    const store = useStore();

    // URL backend, ví dụ: http://localhost:5000
    const API_URL = import.meta.env.VITE_API_IMAGE_URL;

    const allBooks = computed(() => store.getters["book/allBooks"]);

    const books = computed(() => {
      if (!searchTerm.value) return allBooks.value;

      const search = searchTerm.value.toLowerCase().trim();
      return allBooks.value.filter(
        (book) =>
          book.tenSach.toLowerCase().includes(search) ||
          book.maSach.toLowerCase().includes(search) ||
          book.maNXB?.tenNXB.toLowerCase().includes(search) ||
          book.nguonGoc.toLowerCase().includes(search) ||
          (book.maTacGia?.tenTacGia &&
            book.maTacGia.tenTacGia.toLowerCase().includes(search))
      );
    });

    const fetchBooks = async () => {
      try {
        loading.value = true;
        await store.dispatch("book/fetchBooks");
      } catch (err) {
        error.value = err.message;
        console.error("Error fetching books:", err);
      } finally {
        loading.value = false;
      }
    };

    // 👉 Tính URL ảnh đúng, xử lý cả 2 kiểu imagePath:
    // "uploads/xxx.webp" hoặc "xxx.webp"
    const getBookImage = (book) => {
      if (book.imagePath) {
        if (book.imagePath.startsWith("uploads/")) {
          return `${API_URL}/${book.imagePath}`;
        }
        return `${API_URL}/uploads/${book.imagePath}`;
      }
      return `${API_URL}/uploads/default-book.jpg`;
    };

    const borrowBook = (bookId) => {
      selectedBook.value = books.value.find((book) => book._id === bookId);
      selectedBookId.value = bookId;
      showConfirmModal.value = true;
    };

    const closeConfirmModal = () => {
      showConfirmModal.value = false;
      selectedBookId.value = null;
      selectedBook.value = null;
    };

    const handleConfirmBorrow = async () => {
      try {
        loading.value = true;
        await store.dispatch(
          "borrow/createBorrowRequest",
          selectedBookId.value
        );
        proxy.$toast.show(
          "Yêu cầu mượn sách đã được gửi. Vui lòng chờ quản lý duyệt!",
          "success"
        );
        closeConfirmModal();
        await fetchBooks();
      } catch (error) {
        proxy.$toast.show(
          error.response?.data?.message || "Có lỗi xảy ra",
          "danger"
        );
      } finally {
        loading.value = false;
      }
    };

    const clearError = () => {
      error.value = null;
      store.commit("book/SET_ERROR", null);
    };

    const handleImageError = (event) => {
      event.target.src = `${API_URL}/uploads/default-book.jpg`;
    };

    onMounted(fetchBooks);

    return {
      books,
      loading,
      error,
      searchTerm,
      borrowBook,
      showConfirmModal,
      closeConfirmModal,
      handleConfirmBorrow,
      selectedBook,
      clearError,
      handleImageError,
      API_URL,
      getBookImage,
    };
  },
};
</script>

<style scoped>
/* ================================
   BOOK CARD
================================ */
.book-card {
  max-width: 280px;
  margin: 0 auto;
  border-radius: 10px;
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  background: #ffffff;
  border: 1px solid #e3f2fd;
}

.book-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 22px rgba(30, 136, 229, 0.2);
}

/* ================================
   IMAGE
================================ */
.card-img-container {
  height: 200px;
  background-color: #f1f7ff;
  overflow: hidden;
}

.card-img-top {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.35s ease;
}

.book-card:hover .card-img-top {
  transform: scale(1.06);
}

/* ================================
   TEXT
================================ */
.card-title {
  font-size: 1rem;
  font-weight: 700;
  color: #0d47a1;
  margin-bottom: 6px;
  min-height: 40px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.card-text strong {
  font-weight: 600;
  color: #1565c0;
}

.small {
  font-size: 0.88rem;
}

/* ================================
   STOCK STATUS
================================ */
.text-danger {
  color: #d32f2f !important;
  font-weight: 700;
}

.text-warning {
  color: #ef6c00 !important;
  font-weight: 700;
}

.text-success {
  color: #1b5e20 !important;
  font-weight: 700;
}

.status-text {
  font-size: 0.75rem;
  color: #78909c;
  font-style: italic;
}

/* ================================
   CARD FOOTER
================================ */
.card-footer {
  background: #ffffff;
  border-top: 1px solid #e0e0e0;
}

/* ================================
   PRIMARY BUTTON – BLUE
================================ */
.btn-primary {
  background: linear-gradient(135deg, #42a5f5 0%, #1e88e5 100%);
  border: none;
  font-weight: 600;
  padding: 8px 14px;
  border-radius: 8px;
  transition: 0.25s ease;
  font-size: 0.9rem;
}

.btn-primary:hover:not(:disabled) {
  background: #1e88e5;
  box-shadow: 0 4px 12px rgba(30, 136, 229, 0.35);
  transform: translateY(-1px);
}

.btn-primary:disabled {
  opacity: 0.6;
}

/* ================================
   SEARCH INPUT
================================ */
.input-group {
  max-width: 480px;
}

.form-control {
  border: 1px solid #90caf9;
  border-right: none;
  border-radius: 10px 0 0 10px;
  transition: 0.25s ease;
  font-size: 0.95rem;
}

.form-control:focus {
  border-color: #42a5f5;
  box-shadow: 0 0 0 3px rgba(66, 165, 245, 0.25);
}

.input-group-text {
  background: #e3f2fd;
  border: 1px solid #90caf9;
  border-left: none;
  border-radius: 0 10px 10px 0;
  color: #1565c0;
}

/* ================================
   ERROR ALERT
================================ */
.alert-danger {
  border-radius: 10px;
  border-left: 4px solid #d32f2f;
}

/* ================================
   MODAL
================================ */
.modal-content {
  border-radius: 12px;
  border: none;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
}

.modal-header {
  background: #e3f2fd;
  border-bottom: none;
}

.modal-title {
  color: #1565c0;
  font-weight: 700;
}

.modal-footer .btn-secondary {
  background: #eceff1;
  color: #455a64;
  border: none;
  transition: 0.2s ease;
}

.modal-footer .btn-secondary:hover {
  background: #cfd8dc;
}

.modal-backdrop {
  background-color: rgba(0, 0, 0, 0.45) !important;
}

/* ================================
   LOADING
================================ */
.loading-spinner {
  color: #1e88e5;
}
</style>
