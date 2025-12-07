<template>
  <div class="register-background">
    <div class="register-box animate-fadeIn">
      <!-- Left Image -->
      <div class="register-left">
        <div class="image-wrapper">
          <img src="../../assets/anh2.png" class="register-image" />
        </div>
      </div>

      <!-- Right Form -->
      <div class="register-right">
        <LoadingSpinner :show="loading" />

        <div class="register-title">
          <h1>Đăng ký tài khoản độc giả</h1>
          <p>Tạo tài khoản để dễ dàng mượn và trả sách</p>
        </div>

        <form @submit.prevent="handleSubmit" novalidate class="register-form">
          <!-- Error message -->
          <div v-if="error" class="alert-error">
            {{ error }}
            <button type="button" class="alert-close" @click="clearError">
              ×
            </button>
          </div>

          <!-- Form fields -->
          <div class="form-group">
            <label>Mã độc giả <span class="required">*</span></label>
            <input
              v-model="formData.maDocGia"
              type="text"
              class="form-control"
              placeholder="Nhập mã độc giả"
              @input="validateField('maDocGia')"
            />
            <div class="error-message" v-if="errors.maDocGia">
              {{ errors.maDocGia }}
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label>Họ <span class="required">*</span></label>
              <input
                v-model="formData.hoLot"
                type="text"
                class="form-control"
                placeholder="Nhập họ"
                @input="validateField('hoLot')"
              />
              <div class="error-message" v-if="errors.hoLot">
                {{ errors.hoLot }}
              </div>
            </div>
            <div class="form-group">
              <label>Tên <span class="required">*</span></label>
              <input
                v-model="formData.ten"
                type="text"
                class="form-control"
                placeholder="Nhập tên"
                @input="validateField('ten')"
              />
              <div class="error-message" v-if="errors.ten">
                {{ errors.ten }}
              </div>
            </div>
          </div>

          <div class="form-group">
            <label>Ngày sinh <span class="required">*</span></label>
            <input
              v-model="formData.ngaySinh"
              type="date"
              class="form-control"
              @input="validateField('ngaySinh')"
            />
            <div class="error-message" v-if="errors.ngaySinh">
              {{ errors.ngaySinh }}
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label>Giới tính <span class="required">*</span></label>
              <select
                v-model="formData.phai"
                class="form-control"
                @change="validateField('phai')"
              >
                <option value="Nam">Nam</option>
                <option value="Nữ">Nữ</option>
              </select>
              <div class="error-message" v-if="errors.phai">
                {{ errors.phai }}
              </div>
            </div>
            <div class="form-group">
              <label>Điện thoại <span class="required">*</span></label>
              <input
                v-model="formData.dienThoai"
                type="tel"
                class="form-control"
                placeholder="Số điện thoại"
                @input="validateField('dienThoai')"
              />
              <div class="error-message" v-if="errors.dienThoai">
                {{ errors.dienThoai }}
              </div>
            </div>
          </div>

          <div class="form-group">
            <label>Địa chỉ <span class="required">*</span></label>
            <input
              v-model="formData.diaChi"
              type="text"
              class="form-control"
              placeholder="Nhập địa chỉ"
              @input="validateField('diaChi')"
            />
            <div class="error-message" v-if="errors.diaChi">
              {{ errors.diaChi }}
            </div>
          </div>

          <div class="form-group">
            <label>Email <span class="required">*</span></label>
            <input
              v-model="formData.email"
              type="email"
              class="form-control"
              placeholder="Nhập email"
              @input="validateField('email')"
            />
            <div class="error-message" v-if="errors.email">
              {{ errors.email }}
            </div>
          </div>

          <div class="form-row">
            <div class="form-group password-group">
              <label>Mật khẩu <span class="required">*</span></label>
              <div class="password-input-wrapper">
                <input
                  v-model="formData.password"
                  :type="showPassword ? 'text' : 'password'"
                  class="form-control"
                  placeholder="Nhập mật khẩu"
                  @input="validateField('password')"
                />
                <button
                  type="button"
                  class="password-toggle"
                  @click="togglePasswordVisibility"
                >
                  <i
                    :class="showPassword ? 'fas fa-eye-slash' : 'fas fa-eye'"
                  ></i>
                </button>
              </div>
              <div class="error-message" v-if="errors.password">
                {{ errors.password }}
              </div>
            </div>

            <div class="form-group password-group">
              <label>Xác nhận mật khẩu <span class="required">*</span></label>
              <div class="password-input-wrapper">
                <input
                  v-model="formData.confirmPassword"
                  :type="showPassword ? 'text' : 'password'"
                  class="form-control"
                  placeholder="Nhập lại mật khẩu"
                  @input="validateField('confirmPassword')"
                />
                <button
                  type="button"
                  class="password-toggle"
                  @click="togglePasswordVisibility"
                >
                  <i
                    :class="showPassword ? 'fas fa-eye-slash' : 'fas fa-eye'"
                  ></i>
                </button>
              </div>
              <div class="error-message" v-if="errors.confirmPassword">
                {{ errors.confirmPassword }}
              </div>
            </div>
          </div>

          <button type="submit" class="btn-register" :disabled="loading">
            {{ loading ? "Đang xử lý..." : "Đăng ký" }}
          </button>

          <p class="login-link">
            Đã có tài khoản? <router-link to="/login">Đăng nhập</router-link>
          </p>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed } from "vue";
import { useStore } from "vuex";
import { useRouter } from "vue-router";
import LoadingSpinner from "@/components/LoadingSpinner.vue";
import { showError, showSuccess } from "@/utils/notifications";

export default {
  name: "RegisterForm",
  components: { LoadingSpinner },
  setup() {
    const store = useStore();
    const router = useRouter();
    const formData = ref({
      maDocGia: "",
      hoLot: "",
      ten: "",
      ngaySinh: "",
      phai: "Nam",
      diaChi: "",
      dienThoai: "",
      email: "",
      password: "",
      confirmPassword: "",
    });
    const errors = ref({});
    const loading = computed(() => store.state.auth.loading);
    const error = computed(() => store.state.auth.error);
    const showPassword = ref(false);

    const validateField = (field) => {
      const newErrors = { ...errors.value };
      // Validation giống login nhưng cho tất cả field
      // ...
      errors.value = newErrors;
    };

    const handleSubmit = async () => {
      if (Object.keys(errors.value).length) return;
      try {
        await store.dispatch("auth/registerReader", formData.value);
        showSuccess("Đăng ký thành công");
        router.push("/reader");
      } catch (err) {
        showError(err);
      }
    };

    const togglePasswordVisibility = () =>
      (showPassword.value = !showPassword.value);
    const clearError = () => store.commit("auth/SET_ERROR", null);

    return {
      formData,
      loading,
      error,
      errors,
      showPassword,
      togglePasswordVisibility,
      handleSubmit,
      clearError,
      validateField,
    };
  },
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

/* BACKGROUND */
.register-background {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background: linear-gradient(135deg, #e3f2fd, #90caf9, #42a5f5);
  font-family: "Segoe UI", sans-serif;
}

/* BOX */
.register-box {
  display: flex;
  width: 100%;
  max-width: 1100px;
  height: 650px;
  border-radius: 20px;
  overflow: hidden;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(15px);
  box-shadow: 0 25px 60px rgba(33, 150, 243, 0.2);
}

/* LEFT IMAGE */
.register-left {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #64b5f6, #42a5f5);
  padding: 30px;
}
.register-image {
  width: 80%;
  object-fit: contain;
  animation: floatImage 4s ease-in-out infinite;
}
@keyframes floatImage {
  0% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-15px);
  }
  100% {
    transform: translateY(0);
  }
}

/* RIGHT FORM */
.register-right {
  flex: 1;
  padding: 35px;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  background: white;
  overflow-y: auto;
}

/* TITLE */
.register-title {
  text-align: center;
  margin-bottom: 20px;
}
.register-title h1 {
  font-size: 2rem;
  font-weight: 700;
  background: linear-gradient(135deg, #0d47a1, #1976d2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 5px;
}
.register-title p {
  color: #1565c0;
  font-size: 1rem;
}

/* FORM */
.register-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}
.form-group {
  display: flex;
  flex-direction: column;
}
.form-group label {
  font-weight: 500;
  color: #1565c0;
  margin-bottom: 4px;
}
.required {
  color: #d32f2f;
}

/* INPUT */
.form-control {
  padding: 12px 14px;
  border: 1px solid #90caf9;
  border-radius: 10px;
  font-size: 0.95rem;
  transition: all 0.25s ease;
  background: #e3f2fd;
  color: #0d47a1;
}
.form-control:focus {
  outline: none;
  border-color: #1976d2;
  background: white;
  box-shadow: 0 0 0 2px rgba(33, 150, 243, 0.2);
}
.form-control.is-invalid {
  border-color: #f44336;
  background: #ffebee;
}

/* PASSWORD ICON */
.password-toggle {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  border: none;
  background: transparent;
  color: #78909c;
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 4px;
  transition: color 0.2s ease;
}
.password-toggle:hover {
  color: #1976d2;
}

/* ALERT */
.alert-error {
  background: #ffebee;
  color: #c62828;
  border-left: 4px solid #e57373;
  padding: 10px 15px;
  border-radius: 8px;
  position: relative;
}
.alert-close {
  position: absolute;
  right: 15px;
  top: 10px;
  border: none;
  background: transparent;
  font-size: 1.2rem;
  cursor: pointer;
  font-weight: bold;
}

/* BUTTON */
.btn-register {
  background: linear-gradient(135deg, #2196f3, #1565c0);
  color: white;
  border: none;
  padding: 14px 0;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  margin-top: 10px;
}
.btn-register:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(33, 150, 243, 0.3);
}

/* LOGIN LINK */
.login-link {
  text-align: center;
  margin-top: 10px;
  font-size: 0.95rem;
  color: #1565c0;
}
.login-link a {
  color: #2196f3;
  font-weight: 600;
  text-decoration: none;
}
.login-link a:hover {
  color: #1565c0;
}

/* Fade animation */
.animate-fadeIn {
  animation: fadeIn 1s ease-out forwards;
}
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
