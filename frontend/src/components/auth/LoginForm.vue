<template>
  <div class="login-background">
    <div class="login-box animate-fadeIn">
      <!-- Left Image -->
      <div class="login-left">
        <div class="image-wrapper">
          <img src="../../assets/anh2.png" class="login-image" />
        </div>
      </div>

      <!-- Right Form -->
      <div class="login-right">
        <LoadingSpinner :show="loading" />

        <div class="login-title">
          <h1>Đăng nhập</h1>
          <p>Đăng nhập để truy cập tài khoản của bạn</p>
        </div>

        <!-- User Type Tabs -->
        <div class="user-type-tabs">
          <button
            class="tab-button"
            :class="{ active: userType === 'reader' }"
            @click="userType = 'reader'"
          >
            Độc giả
          </button>
          <button
            class="tab-button"
            :class="{ active: userType === 'staff' }"
            @click="userType = 'staff'"
          >
            Nhân viên
          </button>
        </div>

        <form @submit.prevent="handleSubmit" novalidate class="login-form">
          <!-- Error message -->
          <div v-if="error" class="alert-error">
            {{ error }}
            <button type="button" class="alert-close" @click="clearError">
              ×
            </button>
          </div>

          <!-- Staff ID -->
          <div class="form-group" v-if="userType === 'staff'">
            <label>MSNV <span class="required">*</span></label>
            <input
              v-model="credentials.MSNV"
              type="text"
              class="form-control"
              :class="{ 'is-invalid': errors.MSNV }"
              placeholder="Nhập MSNV"
              required
              @input="validateField('MSNV')"
            />
            <div class="error-message" v-if="errors.MSNV">
              {{ errors.MSNV }}
            </div>
          </div>

          <!-- Email -->
          <div class="form-group" v-if="userType === 'reader'">
            <label>Email <span class="required">*</span></label>
            <input
              v-model="credentials.email"
              type="email"
              class="form-control"
              :class="{ 'is-invalid': errors.email }"
              placeholder="Nhập email"
              required
              @input="validateField('email')"
            />
            <div class="error-message" v-if="errors.email">
              {{ errors.email }}
            </div>
          </div>

          <!-- Password -->
          <div class="form-group password-group">
            <label>Mật khẩu <span class="required">*</span></label>
            <div class="password-input-wrapper">
              <input
                v-model="credentials.password"
                :type="showPassword ? 'text' : 'password'"
                class="form-control"
                :class="{ 'is-invalid': errors.password }"
                placeholder="Nhập mật khẩu"
                required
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

          <button type="submit" class="btn-login" :disabled="loading">
            {{ loading ? "Đang xử lý..." : "Đăng nhập" }}
          </button>

          <p class="register-link">
            Chưa có tài khoản?
            <router-link to="/register">Đăng ký ngay</router-link>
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
import { showError } from "@/utils/notifications";

export default {
  name: "LoginForm",
  components: { LoadingSpinner },
  setup() {
    const store = useStore();
    const router = useRouter();
    const userType = ref("reader");
    const credentials = ref({ MSNV: "", email: "", password: "" });
    const errors = ref({});
    const showPassword = ref(false);

    const loading = computed(() => store.state.auth.loading);
    const error = computed(() => store.state.auth.error);

    const validateField = (field) => {
      const newErrors = { ...errors.value };
      if (field === "MSNV" && userType.value === "staff") {
        if (!credentials.value.MSNV) newErrors.MSNV = "MSNV là bắt buộc";
        else delete newErrors.MSNV;
      }
      if (field === "email" && userType.value === "reader") {
        if (!credentials.value.email) newErrors.email = "Email là bắt buộc";
        else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(credentials.value.email))
          newErrors.email = "Email không hợp lệ";
        else delete newErrors.email;
      }
      if (field === "password") {
        if (!credentials.value.password)
          newErrors.password = "Mật khẩu là bắt buộc";
        else if (credentials.value.password.length < 5)
          newErrors.password = "Mật khẩu phải có ít nhất 5 ký tự";
        else if (!/(?=.*[A-Za-z])(?=.*\d).+/.test(credentials.value.password))
          newErrors.password = "Mật khẩu phải chứa cả chữ và số";
        else delete newErrors.password;
      }
      errors.value = newErrors;
    };

    const validateForm = () => {
      ["MSNV", "email", "password"].forEach((field) => validateField(field));
      return Object.keys(errors.value).length === 0;
    };

    const handleSubmit = async () => {
      if (!validateForm()) return;
      try {
        if (userType.value === "staff") {
          await store.dispatch("auth/loginStaff", credentials.value);
          router.push("/admin");
        } else {
          await store.dispatch("auth/loginReader", credentials.value);
          router.push("/reader");
        }
      } catch (err) {
        showError(err);
      }
    };

    const togglePasswordVisibility = () =>
      (showPassword.value = !showPassword.value);
    const clearError = () => store.commit("auth/SET_ERROR", null);

    return {
      userType,
      credentials,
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
.login-background {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background: linear-gradient(135deg, #e3f2fd, #90caf9, #42a5f5);
  font-family: "Segoe UI", sans-serif;
}

/* LOGIN BOX */
.login-box {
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
.login-left {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #64b5f6, #42a5f5);
  padding: 30px;
}

.image-wrapper {
  max-width: 80%;
}
.login-image {
  width: 100%;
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
.login-right {
  flex: 1;
  padding: 35px;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  background: white;
}

/* TITLE */
.login-title {
  text-align: center;
  margin-bottom: 20px;
}
.login-title h1 {
  font-size: 2rem;
  font-weight: 700;
  background: linear-gradient(135deg, #0d47a1, #1976d2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 5px;
}
.login-title p {
  color: #1565c0;
  font-size: 1rem;
}

/* USER TYPE TABS */
.user-type-tabs {
  display: flex;
  margin-bottom: 20px;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid #90caf9;
}

.tab-button {
  flex: 1;
  padding: 10px 16px;
  border: none;
  background: #e3f2fd;
  color: #1565c0;
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.tab-button.active {
  background: #2196f3;
  color: white;
}

.tab-button:hover:not(.active) {
  background: #bbdefb;
}

/* FORM */
.login-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.form-group label {
  font-weight: 500;
  color: #1565c0;
  font-size: 0.9rem;
  margin-bottom: 4px;
}

.required {
  color: #d32f2f;
}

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

.password-toggle:hover {
  color: #1976d2;
}

/* BUTTON */
.btn-login {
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

.btn-login:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(33, 150, 243, 0.3);
}

/* ERROR */
.alert-error {
  background: #ffebee;
  color: #c62828;
  border-left: 4px solid #e57373;
  padding: 8px 12px;
  border-radius: 6px;
  margin-bottom: 8px;
}

/* REGISTER LINK */
.register-link {
  text-align: center;
  margin-top: 10px;
  font-size: 0.9rem;
}
.register-link a {
  color: #2196f3;
  font-weight: 600;
  text-decoration: none;
}
.register-link a:hover {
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
