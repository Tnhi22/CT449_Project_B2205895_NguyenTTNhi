<template>
  <div class="home-background">
    <!-- Background floating shapes -->
    <div class="floating-shapes">
      <span v-for="n in 10" :key="n" class="shape"></span>
    </div>

    <div class="home-container">
      <!-- LEFT SIDE -->
      <div class="home-left">
        <div class="home-content animate-fadeIn">
          <div class="home-title">
            <h1>Hệ thống quản lý thư viện</h1>
            <p class="home-subtitle">
              Chào mừng bạn đến với thư viện trực tuyến
            </p>
          </div>

          <div class="home-description">
            <p>
              Khám phá kho sách phong phú với hàng ngàn đầu sách hay. Đăng nhập
              để tìm kiếm, mượn và quản lý tài khoản dễ dàng.
            </p>
          </div>

          <div class="home-actions">
            <router-link to="/login" class="btn-primary">
              <i class="fas fa-sign-in-alt"></i>
              Đăng nhập
            </router-link>

            <router-link to="/register" class="btn-secondary">
              <i class="fas fa-user-plus"></i>
              Đăng ký
            </router-link>
          </div>
        </div>
      </div>

      <!-- RIGHT SIDE - IMAGE -->
      <div class="home-right animate-slideUp">
        <div class="image-wrapper">
          <img
            src="../assets/ảnh.jpg"
            class="home-image"
            alt="Library Illustration"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "HomeView",
};
</script>

<style scoped>
/* GLOBAL */
* {
  margin: 0;
  box-sizing: border-box;
}

/* BLUE GRADIENT BACKGROUND */
.home-background {
  min-height: 100vh;
  padding: 20px;
  display: flex;
  justify-content: center;
  align-items: center;

  background: linear-gradient(135deg, #e3f2fd, #bbdefb, #90caf9);
  font-family: "Segoe UI", sans-serif;

  position: relative;
  overflow: hidden;
}

/* FLOATING SHAPES */
.floating-shapes .shape {
  position: absolute;
  width: 180px;
  height: 180px;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 30%;
  animation: float 8s infinite ease-in-out;
}

@keyframes float {
  0% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-40px) rotate(10deg);
  }
  100% {
    transform: translateY(0) rotate(0deg);
  }
}

/* random positions */
.shape:nth-child(1) {
  top: 4%;
  left: 10%;
  animation-delay: 0s;
}
.shape:nth-child(2) {
  top: 60%;
  left: 5%;
  animation-delay: 1s;
}
.shape:nth-child(3) {
  top: 80%;
  left: 30%;
  animation-delay: 2s;
}
.shape:nth-child(4) {
  top: 15%;
  left: 70%;
  animation-delay: 0.5s;
}
.shape:nth-child(5) {
  top: 50%;
  left: 85%;
  animation-delay: 1.2s;
}

/* MAIN WRAPPER */
.home-container {
  display: flex;
  width: 100%;
  max-width: 1250px;
  min-height: 600px;
  border-radius: 25px;

  background: rgba(255, 255, 255, 0.5);
  backdrop-filter: blur(25px);

  box-shadow: 0 25px 60px rgba(25, 118, 210, 0.2);
  overflow: hidden;
  position: relative;
  z-index: 10;
}

/* LEFT SECTION */
.home-left {
  flex: 1;
  padding: 60px 50px;
  display: flex;
  align-items: center;

  background: rgba(255, 255, 255, 0.35);
  backdrop-filter: blur(15px);
}

.home-title h1 {
  font-size: 2.8rem;
  font-weight: 800;
  line-height: 1.2;

  background: linear-gradient(135deg, #0d47a1, #1976d2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.home-subtitle {
  color: #1565c0;
  font-size: 1.2rem;
  margin-top: 8px;
}

.home-description p {
  color: #345f7a;
  margin: 22px 0 40px;
  font-size: 1.05rem;
  line-height: 1.6;
}

/* BUTTONS */
.home-actions {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.btn-primary,
.btn-secondary {
  padding: 14px 32px;
  border-radius: 14px;
  font-size: 1rem;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
  transition: all 0.25s ease;
}

/* PRIMARY = BLUE */
.btn-primary {
  background: linear-gradient(135deg, #2196f3, #1565c0);
  color: white;
  box-shadow: 0 6px 18px rgba(33, 150, 243, 0.35);
}

.btn-primary:hover {
  transform: translateY(-3px);
  background: linear-gradient(135deg, #1565c0, #0d47a1);
}

/* SECONDARY = OUTLINE BLUE */
.btn-secondary {
  border: 2px solid #2196f3;
  color: #1976d2;
  background: white;
}

.btn-secondary:hover {
  background: #2196f3;
  color: white;
  transform: translateY(-3px);
}

/* RIGHT IMAGE */
.home-right {
  flex: 1;
  background: linear-gradient(135deg, #64b5f6, #42a5f5);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px;
}

.image-wrapper {
  max-width: 200%;
  animation: floatImage 4s ease-in-out infinite;
}

@keyframes floatImage {
  0% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-18px);
  }
  100% {
    transform: translateY(0);
  }
}

.home-image {
  width: 100%;
  filter: drop-shadow(0 10px 35px rgba(0, 0, 0, 0.2));
}

/* Fade + Slide animation */
.animate-fadeIn {
  animation: fadeIn 1s ease-out forwards;
}
.animate-slideUp {
  animation: slideUp 1.2s ease-out forwards;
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

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
