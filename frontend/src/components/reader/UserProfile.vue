<template>
  <div class="user-profile">
    <h2>Thông tin cá nhân</h2>
    <div v-if="loading" class="text-center">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Đang tải...</span>
      </div>
    </div>
    <div v-else-if="error" class="alert alert-danger" role="alert">
      {{ error }}
    </div>
    <div v-else class="profile-details">
      <form
        @submit.prevent="handleUpdateProfile"
        class="needs-validation"
        novalidate
      >
        <div class="mb-3">
          <label for="hoLot" class="form-label"
            >Họ<span class="text-danger">*</span></label
          >
          <input
            type="text"
            class="form-control"
            id="hoLot"
            v-model="userProfile.hoLot"
            :class="{ 'is-invalid': errors.hoLot }"
            required
          />
          <div class="invalid-feedback" v-if="errors.hoLot">
            {{ errors.hoLot }}
          </div>
        </div>

        <div class="mb-3">
          <label for="ten" class="form-label"
            >Tên <span class="text-danger">*</span></label
          >
          <input
            type="text"
            class="form-control"
            id="ten"
            v-model="userProfile.ten"
            :class="{ 'is-invalid': errors.ten }"
            required
          />
          <div class="invalid-feedback" v-if="errors.ten">{{ errors.ten }}</div>
        </div>

        <div class="mb-3">
          <label for="ngaySinh" class="form-label">Ngày sinh</label>
          <input
            type="date"
            class="form-control"
            id="ngaySinh"
            v-model="userProfile.ngaySinh"
            :class="{ 'is-invalid': errors.ngaySinh }"
          />
          <div class="invalid-feedback" v-if="errors.ngaySinh">
            {{ errors.ngaySinh }}
          </div>
        </div>

        <div class="mb-3">
          <label for="phai" class="form-label">Giới tính</label>
          <select
            class="form-select"
            id="phai"
            v-model="userProfile.phai"
            :class="{ 'is-invalid': errors.phai }"
          >
            <option value="Nam">Nam</option>
            <option value="Nữ">Nữ</option>
            <option value="Khác">Khác</option>
          </select>
          <div class="invalid-feedback" v-if="errors.phai">
            {{ errors.phai }}
          </div>
        </div>

        <div class="mb-3">
          <label for="diaChi" class="form-label">Địa chỉ</label>
          <input
            type="text"
            class="form-control"
            id="diaChi"
            v-model="userProfile.diaChi"
            :class="{ 'is-invalid': errors.diaChi }"
          />
          <div class="invalid-feedback" v-if="errors.diaChi">
            {{ errors.diaChi }}
          </div>
        </div>

        <div class="mb-3">
          <label for="dienThoai" class="form-label">Số điện thoại</label>
          <input
            type="text"
            class="form-control"
            id="dienThoai"
            v-model="userProfile.dienThoai"
            :class="{ 'is-invalid': errors.dienThoai }"
          />
          <div class="invalid-feedback" v-if="errors.dienThoai">
            {{ errors.dienThoai }}
          </div>
        </div>

        <div class="mb-3">
          <label for="email" class="form-label">Email</label>
          <input
            type="email"
            class="form-control"
            id="email"
            v-model="userProfile.email"
            :class="{ 'is-invalid': errors.email }"
          />
          <div class="invalid-feedback" v-if="errors.email">
            {{ errors.email }}
          </div>

          <br />
          <div class="mb-3">
            <a href="#" class="text-primary" @click.prevent="showPasswordHelp">
              Quên mật khẩu?
            </a>
          </div>
          <br />
          <div
            v-if="showPasswordMessage"
            class="alert alert-warning alert-dismissible fade show mb-3"
            role="alert"
          >
            Vui lòng liên hệ quản trị viên để được hỗ trợ đổi mật khẩu.
            <button
              type="button"
              class="btn-close"
              @click="showPasswordMessage = false"
            ></button>
          </div>
        </div>

        <div class="text-end">
          <button
            type="button"
            class="btn btn-secondary me-2"
            @click="cancelUpdate"
          >
            Hủy
          </button>
          <button type="submit" class="btn btn-primary" :disabled="loading">
            {{ loading ? "Đang lưu..." : "Cập nhật thông tin" }}
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from "vue";
import { useStore } from "vuex";
import { showError, showSuccess } from "@/utils/notifications";
import { useRouter } from "vue-router";

export default {
  name: "UserProfile",
  setup() {
    const showPasswordMessage = ref(false);
    const store = useStore();
    const userProfile = ref({
      hoLot: "",
      ten: "",
      ngaySinh: "",
      phai: "Nam",
      diaChi: "",
      dienThoai: "",
      email: "",
    });

    const router = useRouter(); //
    const errors = ref({});
    const loading = ref(false);
    const error = ref(null); //
    const message = ref(""); //
    const showPasswordHelp = () => {
      showPasswordMessage.value = true;
    };

    // Hàm chuyển đổi định dạng ISO sang yyyy-MM-dd
    const formatDate = (dateStr) => {
      if (!dateStr) return "";
      return dateStr.split("T")[0]; // Lấy phần yyyy-MM-dd
    };

    const fetchProfile = async () => {
      try {
        loading.value = true;
        error.value = null;
        const response = await store.dispatch("auth/updateProfile", {}); // Gọi để lấy profile
        userProfile.value = {
          ...response.data,
          ngaySinh: formatDate(response.data.ngaySinh), // Chuyển đổi định dạng ngày
        };
      } catch (err) {
        error.value = err.message || "Không thể tải thông tin cá nhân";
        showError(error.value);
      } finally {
        loading.value = false;
      }
    };
    const validateForm = () => {
      const newErrors = {};
      if (!userProfile.value.hoLot) newErrors.hoLot = "Họ lót là bắt buộc";
      if (!userProfile.value.ten) newErrors.ten = "Tên là bắt buộc";
      if (
        userProfile.value.ngaySinh &&
        isNaN(new Date(userProfile.value.ngaySinh))
      ) {
        newErrors.ngaySinh = "Ngày sinh không hợp lệ";
      }
      if (!userProfile.value.dienThoai.match(/^\d{10}$/)) {
        newErrors.dienThoai = "Số điện thoại phải gồm 10 chữ số";
      }
      if (
        userProfile.value.email &&
        !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(userProfile.value.email)
      ) {
        newErrors.email = "Email không hợp lệ";
      }

      errors.value = newErrors;
      return Object.keys(newErrors).length === 0;
    };

    const handleUpdateProfile = async () => {
      if (!validateForm()) return;
      try {
        loading.value = true;
        error.value = null;
        const allowedFields = [
          "hoLot",
          "ten",
          "ngaySinh",
          "phai",
          "diaChi",
          "dienThoai",
          "email",
        ];
        const updateData = Object.fromEntries(
          Object.entries(userProfile.value).filter(([key]) =>
            allowedFields.includes(key)
          )
        );
        // Chuyển đổi lại ngaySinh về ISO nếu cần, nhưng để server xử lý định dạng
        console.log("Sending update data:", updateData); // Debug
        const response = await store.dispatch("auth/updateProfile", updateData);
        userProfile.value = {
          ...response.data,
          ngaySinh: formatDate(response.data.ngaySinh), // Đảm bảo định dạng sau khi cập nhật
        };
        showSuccess(response.data.message || "Cập nhật thông tin thành công");
        message.value = "Cập nhật thông tin thành công";
      } catch (err) {
        error.value = err.message || "Cập nhật thông tin thất bại";
        errors.value = err.response?.data?.errors || {};
        console.error(
          "Update profile error:",
          err.response?.data || err.message
        ); // Debug
        showError(error.value);
        message.value = "Cập nhật thông tin thất bại";
      } finally {
        loading.value = false;
      }
    };

    const clearError = () => {
      store.commit("publisher/SET_ERROR", null); //
    };
    const clearMessage = () => {
      message.value = "";
    };

    const cancelUpdate = () => {
      fetchProfile(); // Lấy lại dữ liệu gốc khi hủy
    };

    onMounted(fetchProfile);

    return {
      userProfile,
      errors,
      loading,
      error,
      clearError,
      clearMessage,
      message,
      handleUpdateProfile,
      cancelUpdate,
      showPasswordMessage,
      showPasswordHelp,
    };
  },
};
</script>

<style scoped>
.profile-container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

/* Header */
.profile-header {
  text-align: center;
  background: linear-gradient(135deg, #2196f3 0%, #0d47a1 100%);
  color: white;
  padding: 40px 30px;
  border-radius: 16px;
  margin-bottom: 35px;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.2);
}

.profile-header .title {
  font-size: 32px;
  font-weight: 700;
  letter-spacing: 1px;
}

.profile-header .subtitle {
  opacity: 0.85;
  font-size: 16px;
  margin-top: 8px;
}

/* Card Layout */
.profile-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 35px;
  display: flex;
  gap: 40px;
  flex-wrap: wrap;
  box-shadow: 0 4px 12px rgba(33, 150, 243, 0.15);
  border: 1px solid #e3f2fd;
}

/* Avatar Section */
.avatar-section {
  width: 240px;
  text-align: center;
  border-right: 2px solid #eeeeee;
  padding-right: 25px;
}

.avatar {
  width: 140px;
  height: 140px;
  border-radius: 50%;
  object-fit: cover;
  border: 5px solid #2196f3;
  margin-bottom: 18px;
  transition: transform 0.3s ease;
}

.avatar:hover {
  transform: scale(1.05);
}

.username {
  font-size: 22px;
  font-weight: 700;
  color: #0d47a1;
}

.user-email {
  font-size: 14px;
  color: #546e7a;
}

/* Form Section */
.form-section {
  flex: 1;
}

.form-label {
  font-weight: 600;
  color: #0d47a1;
  margin-bottom: 6px;
  display: inline-block;
}

.form-label span {
  color: red;
}

.form-control,
.form-select {
  padding: 12px;
  border-radius: 8px;
  border: 1px solid #90caf9;
  transition: 0.25s;
  width: 100%;
}

.form-control:focus,
.form-select:focus {
  border-color: #2196f3;
  box-shadow: 0 0 0 3px rgba(33, 150, 243, 0.25);
}

/* Forgot Password */
.forgot-password {
  display: inline-block;
  margin-top: 10px;
  font-size: 14px;
  color: #2196f3;
  cursor: pointer;
  transition: color 0.2s;
}

.forgot-password:hover {
  color: #0d47a1;
  text-decoration: underline;
}

/* Buttons */
.btn-primary {
  background-color: #2196f3;
  border: none;
  padding: 12px 24px;
  font-weight: 600;
  border-radius: 8px;
  color: white;
  transition: background-color 0.3s ease, transform 0.2s;
}

.btn-primary:hover {
  background-color: #0d47a1;
  transform: translateY(-2px);
}

.btn-outline-secondary {
  border: 2px solid #2196f3;
  color: #2196f3;
  background: transparent;
  border-radius: 8px;
  padding: 12px 24px;
  font-weight: 600;
  transition: 0.3s;
}

.btn-outline-secondary:hover {
  background: #e3f2fd;
}
</style>
