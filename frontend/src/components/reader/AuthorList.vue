<template>
  <div class="author-list">
    <LoadingSpinner :show="loading" />

    <h2>Danh sách tác giả</h2>

    <!-- Error Alert. -->
    <div
      v-if="error"
      class="alert alert-danger alert-dismissible fade show"
      role="alert"
    >
      {{ error }}
      <button type="button" class="btn-close" @click="clearError"></button>
    </div>

    <!-- Tìm kiếm -->
    <div class="row mb-4">
      <div class="col-md-6">
        <div class="input-group">
          <input
            type="text"
            class="form-control"
            v-model="searchTerm"
            placeholder="Tìm kiếm tác giả theo tên hoặc mã tác giả"
          />
          <span class="input-group-text">
            <i class="fas fa-search"></i>
          </span>
        </div>
      </div>
    </div>

    <!-- Danh sách tác giả -->
    <div class="row row-cols-1 row-cols-sm-2 row-cols-md-3 row-cols-lg-4 g-4">
      <div class="col" v-for="author in authors" :key="author._id">
        <div class="card h-100 info-card">
          <div class="card-body p-3">
            <h5 class="card-title">{{ author.tenTacGia }}</h5>
            <p class="card-text small mb-2">
              <span class="text-muted">{{ author.maTacGia }}</span>
            </p>
            <p class="card-text small mb-2">
              <strong>Số sách: </strong>
              <span class="badge bg-primary">{{
                getAuthorBookCount(author._id)
              }}</span>
            </p>
          </div>
          <div class="card-footer p-3">
            <button
              class="btn btn-primary btn-sm w-100"
              @click="showAuthorBooks(author)"
            >
              <i class="fas fa-book me-1"></i>
              Xem danh sách sách
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Modal xem sách của tác giả -->
    <div class="modal" tabindex="-1" :class="{ 'd-block': showBooksModal }">
      <div class="modal-dialog modal-lg">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title">
              <i class="fas fa-user-edit me-2"></i>
              Sách của {{ selectedAuthor?.tenTacGia }}
            </h5>
            <button
              type="button"
              class="btn-close"
              @click="closeBooksModal"
            ></button>
          </div>
          <div class="modal-body">
            <div class="table-responsive">
              <table class="table table-striped">
                <thead>
                  <tr>
                    <th>Mã sách</th>
                    <th>Tên sách</th>
                    <th>Nhà xuất bản</th>
                    <th>Năm xuất bản</th>
                    <th>Số quyển</th>
                    <th>Đơn giá</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="book in authorBooks" :key="book._id">
                    <td>{{ book.maSach }}</td>
                    <td>{{ book.tenSach }}</td>
                    <td>{{ book.maNXB?.tenNXB }}</td>
                    <td>{{ book.namXuatBan }}</td>
                    <td>
                      <span
                        :class="{
                          'text-danger fw-bold': book.soQuyen === 0,
                          'text-warning fw-bold':
                            book.soQuyen > 0 && book.soQuyen < 3,
                          'text-success': book.soQuyen >= 3,
                        }"
                        >{{ book.soQuyen }}</span
                      >
                      <br />
                      <small class="text-muted" v-if="book.soQuyen < 3">
                        {{ book.soQuyen === 0 ? "Hết sách" : "Sắp hết sách" }}
                      </small>
                    </td>
                    <td>{{ formatCurrency(book.donGia) }}</td>
                  </tr>
                  <tr v-if="authorBooks.length === 0">
                    <td colspan="6" class="text-center">Không có sách nào</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="modal-backdrop fade show" v-if="showBooksModal"></div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from "vue";
import { useStore } from "vuex";
import LoadingSpinner from "@/components/LoadingSpinner.vue";
import { showError } from "@/utils/notifications";

export default {
  name: "AuthorList",
  components: { LoadingSpinner },
  setup() {
    const store = useStore();
    const searchTerm = ref("");
    const showBooksModal = ref(false);
    const selectedAuthor = ref(null);

    const loading = computed(() => store.getters["author/isLoading"]);
    const error = computed(() => store.getters["author/error"]);
    const allAuthors = computed(() => store.getters["author/allAuthors"]);
    const allBooks = computed(() => store.getters["book/allBooks"]);

    const authors = computed(() => {
      if (!searchTerm.value) return allAuthors.value;
      const search = searchTerm.value.toLowerCase();
      return allAuthors.value.filter(
        (author) =>
          author.tenTacGia.toLowerCase().includes(search) ||
          author.maTacGia.toLowerCase().includes(search)
      );
    });

    const authorBooks = computed(() => {
      if (!selectedAuthor.value) return [];
      return allBooks.value.filter(
        (book) => book.maTacGia?._id === selectedAuthor.value._id
      );
    });

    const getAuthorBookCount = (authorId) => {
      return allBooks.value.filter((book) => book.maTacGia?._id === authorId)
        .length;
    };

    const formatCurrency = (value) => {
      return new Intl.NumberFormat("vi-VN", {
        style: "currency",
        currency: "VND",
      }).format(value);
    };

    const showAuthorBooks = (author) => {
      selectedAuthor.value = author;
      showBooksModal.value = true;
    };

    const closeBooksModal = () => {
      showBooksModal.value = false;
      selectedAuthor.value = null;
    };

    const clearError = () => {
      store.commit("author/SET_ERROR", null);
    };

    onMounted(async () => {
      try {
        await Promise.all([
          store.dispatch("author/fetchAuthors"),
          store.dispatch("book/fetchBooks"),
        ]);
      } catch (err) {
        showError(err.message);
      }
    });

    return {
      authors,
      loading,
      error,
      searchTerm,
      showBooksModal,
      selectedAuthor,
      authorBooks,
      showAuthorBooks,
      closeBooksModal,
      getAuthorBookCount,
      formatCurrency,
      clearError,
    };
  },
};
</script>

<style scoped>
/* === CARD TÁC GIẢ === */
/* === CARD TÁC GIẢ === */
.info-card {
  max-width: 280px;
  margin: 0 auto;
  border-radius: 14px;
  background: #ffffff;
  border: 1px solid #dbe7ff;
  box-shadow: 0 6px 18px rgba(0, 86, 179, 0.08);
  transition: 0.25s ease;
}

.info-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 28px rgba(0, 86, 179, 0.18);
}

/* === TIÊU ĐỀ === */
.card-title {
  font-size: 1.1rem;
  font-weight: 700;
  color: #0d47a1;
}

/* === SUBTEXT === */
.small,
.text-muted {
  font-size: 0.86rem;
  color: #607d8b !important;
}

/* === Badge số sách – xanh dương === */
.badge.bg-primary {
  background: linear-gradient(135deg, #1e88e5, #1565c0);
  padding: 6px 10px;
  font-size: 0.75rem;
  font-weight: 600;
  border-radius: 6px;
}

/* === NÚT XEM SÁCH – xanh dương gradient === */
.btn-primary {
  background: linear-gradient(135deg, #42a5f5 0%, #1e88e5 100%);
  border: none;
  padding: 10px 16px;
  border-radius: 10px;
  font-weight: 600;
  font-size: 0.9rem;
  transition: 0.25s ease;
}

.btn-primary:hover:not(:disabled) {
  background: linear-gradient(135deg, #1e88e5 0%, #0d47a1 100%);
  transform: translateY(-2px);
  box-shadow: 0 6px 18px rgba(0, 86, 179, 0.25);
}

/* === Ô tìm kiếm === */
.input-group {
  max-width: 500px;
  margin: 0 auto;
}

.form-control {
  border-radius: 10px 0 0 10px;
  border: 1px solid #bbdefb;
  padding: 10px 14px;
  transition: 0.25s ease;
}

.form-control:focus {
  border-color: #42a5f5;
  box-shadow: 0 0 0 3px rgba(66, 165, 245, 0.25);
}

.input-group-text {
  background-color: #ffffff;
  border: 1px solid #bbdefb;
  border-radius: 0 10px 10px 0;
  color: #1976d2;
}

/* === BẢNG TRONG MODAL === */
.table-striped > tbody > tr:nth-of-type(odd) {
  background-color: #e3f2fd;
}

.table th {
  background-color: #e1f0ff;
  color: #0d47a1;
  font-weight: 600;
}

.text-danger {
  color: #c62828 !important;
}

.text-warning {
  color: #ef6c00 !important;
}

.text-success {
  color: #2e7d32 !important;
}

/* === MODAL === */
.modal-content {
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 10px 34px rgba(0, 0, 0, 0.2);
}

.modal-header {
  background: linear-gradient(135deg, #42a5f5, #1e88e5);
  color: white;
}

.modal-title {
  font-weight: 700;
  font-size: 1.1rem;
}
</style>
