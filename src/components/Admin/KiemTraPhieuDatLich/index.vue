<template>
  <div class="appointment-lookup">
    <!-- Background Animation -->
    <div class="bg-animation">
      <div class="floating-shapes">
        <div class="shape shape-1"></div>
        <div class="shape shape-2"></div>
        <div class="shape shape-3"></div>
        <div class="shape shape-4"></div>
      </div>
    </div>

    <div class="container">
      <div class="main-content">
        <!-- Header Section -->
        <div class="header-section">
          <div class="header-icon">
            <i class="fas fa-calendar-alt"></i>
          </div>
          <h1 class="main-title">Tra Cứu Lịch Hẹn</h1>
          <p class="subtitle">Nhập mã đặt lịch để kiểm tra thông tin chi tiết</p>
        </div>

        <div class="content-wrapper">
          <!-- Search Section -->
          <div class="search-section">
            <div class="search-container">
              <div class="search-header">
                <i class="fas fa-search"></i>
                <span>Tìm kiếm lịch hẹn</span>
              </div>
              
              <div class="search-form">
                <div class="input-wrapper">
                  <input
                    v-model="search.ma_dat_lich"
                    type="text"
                    class="search-input"
                    placeholder="Nhập mã đặt lịch của bạn..."
                   v-on:change="timKiem"
                    :disabled="loading"
                  />
                  <div class="input-icon">
                    <i class="fas fa-key"></i>
                  </div>
                </div>
                
                <button
                  class="search-btn"
                  :class="{ loading: loading }"
                  :disabled="loading || !search.ma_dat_lich.trim()"
                  @click="timKiem"
                >
                  <span v-if="!loading" class="btn-content">
                    <i class="fas fa-search"></i>
                    Tra cứu ngay
                  </span>
                  <span v-else class="btn-content">
                    <div class="spinner"></div>
                    Đang tìm kiếm...
                  </span>
                </button>
              </div>
            </div>
          </div>

          <!-- Results Section -->
          <div class="results-section">
            <!-- No Results -->
            <transition name="fade">
              <div v-if="status === 0" class="no-results">
                <div class="no-results-icon">
                  <i class="fas fa-search-minus"></i>
                </div>
                <h3>Không tìm thấy kết quả</h3>
                <p>Vui lòng kiểm tra lại mã đặt lịch và thử lại</p>
              </div>
            </transition>

            <!-- Loading State -->
            <transition name="fade">
              <div v-if="loading && status === null" class="loading-state">
                <div class="loading-animation">
                  <div class="pulse-loader">
                    <div class="pulse-dot"></div>
                    <div class="pulse-dot"></div>
                    <div class="pulse-dot"></div>
                  </div>
                </div>
                <p>Đang tìm kiếm thông tin...</p>
              </div>
            </transition>

            <!-- Appointment Details -->
            <transition name="slide-up">
              <div v-if="status === 1" class="appointment-card">
                <div class="card-header">
                  <div class="header-left">
                    <div class="appointment-icon">
                      <i class="fas fa-calendar-check"></i>
                    </div>
                    <div>
                      <h3>Thông Tin Lịch Hẹn</h3>
                      <p class="appointment-code">{{ phieu.ma_dat_lich }}</p>
                    </div>
                  </div>
                  <div class="payment-status">
                    <span
                      class="status-badge"
                      :class="phieu.is_thanh_toan === 1 ? 'paid' : 'pending'"
                    >
                      <i :class="phieu.is_thanh_toan === 1 ? 'fas fa-check-circle' : 'fas fa-clock'"></i>
                      {{ phieu.is_thanh_toan === 1 ? 'Đã thanh toán' : 'Chưa thanh toán' }}
                    </span>
                  </div>
                </div>

                <div class="card-body">
                  <div class="info-grid">
                    <!-- Time Information -->
                    <div class="info-card time-card">
                      <div class="info-header">
                        <i class="fas fa-clock text-blue"></i>
                        <span>Thời gian khám</span>
                      </div>
                      <div class="info-content">
                        <p class="time-range">{{ phieu.thoi_gian_bat_dau }} - {{ phieu.thoi_gian_ket_thuc }}</p>
                      </div>
                    </div>

                    <!-- Department Information -->
                    <div class="info-card">
                      <div class="info-header">
                        <i class="fas fa-stethoscope text-green"></i>
                        <span>Chuyên khoa</span>
                      </div>
                      <div class="info-content">
                        <p>{{ phieu.ten_chuyen_khoa || 'Chưa xác định' }}</p>
                      </div>
                    </div>

                    <!-- Room Information -->
                    <div class="info-card">
                      <div class="info-header">
                        <i class="fas fa-door-open text-orange"></i>
                        <span>Phòng khám</span>
                      </div>
                      <div class="info-content">
                        <p>{{ phieu.ten_phong_kham || 'Chưa xác định' }}</p>
                      </div>
                    </div>

                    <!-- Patient Information -->
                    <div class="info-card patient-card">
                      <div class="info-header">
                        <i class="fas fa-user text-purple"></i>
                        <span>Bệnh nhân</span>
                      </div>
                      <div class="info-content">
                        <p class="patient-name">{{ phieu.ten_benh_nhan }}</p>
                      </div>
                    </div>

                    <!-- Doctor Information -->
                    <div class="info-card doctor-card">
                      <div class="info-header">
                        <i class="fas fa-user-md text-teal"></i>
                        <span>Bác sĩ</span>
                      </div>
                      <div class="info-content">
                        <p class="doctor-name">{{ phieu.ten_bac_si }}</p>
                      </div>
                    </div>

                    <!-- Reason -->
                    <div class="info-card reason-card full-width">
                      <div class="info-header">
                        <i class="fas fa-notes-medical text-red"></i>
                        <span>Lý do khám</span>
                      </div>
                      <div class="info-content">
                        <p class="reason-text">{{ phieu.ly_do_kham || 'Không có thông tin' }}</p>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Card Footer -->
                <div class="card-footer">
                  <button class="action-btn secondary" @click="resetSearch">
                    <i class="fas fa-search"></i>
                    Tra cứu khác
                  </button>
                  <button class="action-btn primary" @click="printAppointment">
                    <i class="fas fa-print"></i>
                    In phiếu hẹn
                  </button>
                </div>
              </div>
            </transition>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Variables */
:root {
  --primary-color: #3b82f6;
  --primary-dark: #2563eb;
  --success-color: #10b981;
  --warning-color: #f59e0b;
  --danger-color: #ef4444;
  --text-primary: #1f2937;
  --text-secondary: #6b7280;
  --text-light: #9ca3af;
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --bg-accent: #f1f5f9;
  --border-color: #e5e7eb;
  --shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.1);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1);
}

/* Base Styles */
.appointment-lookup {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  position: relative;
  overflow: hidden;
  padding: 20px;
}

/* Background Animation */
.bg-animation {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.floating-shapes {
  position: relative;
  width: 100%;
  height: 100%;
}

.shape {
  position: absolute;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  animation: float 6s ease-in-out infinite;
}

.shape-1 {
  width: 100px;
  height: 100px;
  top: 10%;
  left: 10%;
  animation-delay: 0s;
}

.shape-2 {
  width: 150px;
  height: 150px;
  top: 60%;
  right: 10%;
  animation-delay: 2s;
}

.shape-3 {
  width: 80px;
  height: 80px;
  bottom: 20%;
  left: 20%;
  animation-delay: 4s;
}

.shape-4 {
  width: 120px;
  height: 120px;
  top: 30%;
  right: 30%;
  animation-delay: 1s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
    opacity: 0.3;
  }
  50% {
    transform: translateY(-20px) rotate(180deg);
    opacity: 0.6;
  }
}

/* Container */
.container {
  max-width: 1200px;
  margin: 0 auto;
  position: relative;
  z-index: 1;
}

.main-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 40px;
}

/* Header Section */
.header-section {
  text-align: center;
  margin-top: 40px;
}

.header-icon {
  width: 80px;
  height: 80px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
  backdrop-filter: blur(10px);
  border: 2px solid rgba(255, 255, 255, 0.3);
}

.header-icon i {
  font-size: 32px;
  color: white;
}

.main-title {
  font-size: 2.5rem;
  font-weight: 800;
  color: white;
  margin-bottom: 10px;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.subtitle {
  font-size: 1.1rem;
  color: rgba(255, 255, 255, 0.9);
  font-weight: 400;
}

/* Content Wrapper */
.content-wrapper {
  width: 100%;
  max-width: 800px;
  display: flex;
  flex-direction: column;
  gap: 30px;
}

/* Search Section */
.search-section {
  width: 100%;
}

.search-container {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border-radius: 24px;
  padding: 30px;
  box-shadow: var(--shadow-xl);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.search-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
  color: var(--text-primary);
  font-weight: 600;
  font-size: 1.1rem;
}

.search-header i {
  color: var(--primary-color);
  font-size: 20px;
}

.search-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.input-wrapper {
  position: relative;
}

.search-input {
  width: 100%;
  padding: 16px 20px 16px 50px;
  font-size: 16px;
  border: 2px solid var(--border-color);
  border-radius: 16px;
  background: var(--bg-primary);
  transition: all 0.3s ease;
  font-weight: 500;
}

.search-input:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.search-input:disabled {
  background: var(--bg-accent);
  cursor: not-allowed;
}

.input-icon {
  position: absolute;
  left: 16px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-light);
  font-size: 16px;
}

.search-btn {
  padding: 16px 32px;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  border: none;
  border-radius: 16px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 56px;
}

.search-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.search-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.search-btn.loading {
  background: linear-gradient(135deg, #94a3b8, #64748b);
}

.btn-content {
  display: flex;
  align-items: center;
  gap: 8px;
}

.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top: 2px solid white;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* Results Section */
.results-section {
  width: 100%;
  min-height: 200px;
}

/* No Results */
.no-results {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border-radius: 24px;
  padding: 50px 30px;
  text-align: center;
  box-shadow: var(--shadow-xl);
}

.no-results-icon {
  width: 80px;
  height: 80px;
  background: rgba(239, 68, 68, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
}

.no-results-icon i {
  font-size: 32px;
  color: var(--danger-color);
}

.no-results h3 {
  color: var(--text-primary);
  margin-bottom: 10px;
  font-weight: 600;
}

.no-results p {
  color: var(--text-secondary);
}

/* Loading State */
.loading-state {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border-radius: 24px;
  padding: 50px 30px;
  text-align: center;
  box-shadow: var(--shadow-xl);
}

.loading-animation {
  margin-bottom: 20px;
}

.pulse-loader {
  display: flex;
  justify-content: center;
  gap: 8px;
}

.pulse-dot {
  width: 12px;
  height: 12px;
  background: var(--primary-color);
  border-radius: 50%;
  animation: pulse 1.4s ease-in-out infinite both;
}

.pulse-dot:nth-child(1) { animation-delay: -0.32s; }
.pulse-dot:nth-child(2) { animation-delay: -0.16s; }
.pulse-dot:nth-child(3) { animation-delay: 0s; }

@keyframes pulse {
  0%, 80%, 100% {
    transform: scale(0);
    opacity: 0.5;
  }
  40% {
    transform: scale(1);
    opacity: 1;
  }
}

/* Appointment Card */
.appointment-card {
  background: rgba(255, 255, 255, 0.98);
  backdrop-filter: blur(20px);
  border-radius: 24px;
  overflow: hidden;
  box-shadow: var(--shadow-xl);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.card-header {
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  padding: 25px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: white;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 16px;
}

.appointment-icon {
  width: 50px;
  height: 50px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.appointment-icon i {
  font-size: 22px;
}

.header-left h3 {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 600;
}

.appointment-code {
  margin: 4px 0 0;
  font-size: 0.9rem;
  opacity: 0.9;
  font-weight: 500;
}

.payment-status .status-badge {
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 6px;
}

.status-badge.paid {
  background: var(--success-color);
  color: white;
}

.status-badge.pending {
  background: var(--warning-color);
  color: white;
}

.card-body {
  padding: 30px;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.info-card {
  background: var(--bg-secondary);
  border-radius: 16px;
  padding: 20px;
  border: 1px solid var(--border-color);
  transition: all 0.3s ease;
}

.info-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.info-card.full-width {
  grid-column: 1 / -1;
}

.info-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
  font-weight: 600;
  color: var(--text-secondary);
  font-size: 14px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.info-header i {
  font-size: 16px;
}

.info-content p {
  margin: 0;
  color: var(--text-primary);
  font-weight: 500;
  font-size: 16px;
  line-height: 1.5;
}

.time-range {
  font-size: 18px !important;
  font-weight: 600 !important;
  color: var(--primary-color) !important;
}

.patient-name, .doctor-name {
  font-weight: 600 !important;
}

.reason-text {
  line-height: 1.6 !important;
}

/* Color Classes */
.text-blue { color: var(--primary-color); }
.text-green { color: var(--success-color); }
.text-orange { color: var(--warning-color); }
.text-red { color: var(--danger-color); }
.text-purple { color: #8b5cf6; }
.text-teal { color: #14b8a6; }

/* Card Footer */
.card-footer {
  padding: 20px 30px;
  background: var(--bg-accent);
  display: flex;
  justify-content: space-between;
  gap: 16px;
}

.action-btn {
  padding: 12px 24px;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 8px;
  border: none;
  font-size: 14px;
}

.action-btn.secondary {
  background: white;
  color: var(--text-primary);
  border: 2px solid var(--border-color);
}

.action-btn.primary {
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
}

.action-btn:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

/* Transitions */
.fade-enter-active, .fade-leave-active {
  transition: all 0.4s ease;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

.slide-up-enter-active {
  transition: all 0.5s ease;
}

.slide-up-enter-from {
  opacity: 0;
  transform: translateY(30px);
}

/* Responsive Design */
@media (max-width: 768px) {
  .appointment-lookup {
    padding: 10px;
  }
  
  .main-title {
    font-size: 2rem;
  }
  
  .search-container {
    padding: 20px;
  }
  
  .card-header {
    flex-direction: column;
    gap: 15px;
    align-items: flex-start;
  }
  
  .info-grid {
    grid-template-columns: 1fr;
  }
  
  .card-footer {
    flex-direction: column;
  }
  
  .action-btn {
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .main-title {
    font-size: 1.75rem;
  }
  
  .search-container {
    padding: 16px;
  }
  
  .card-body {
    padding: 20px;
  }
}
</style>

<script>
import baseRequestAdmin from "../../../core/baseRequestAdmin";

export default {
  data() {
    return {
      search: { ma_dat_lich: "" },
      status: null, // null: initial, 0: not found, 1: found
      phieu: {},
      loading: false,
    };
  },
  methods: {
    timKiem() {
      if (!this.search.ma_dat_lich.trim()) {
        this.$toast && this.$toast.error("Vui lòng nhập mã đặt lịch");
        return;
      }
      
      this.loading = true;
      this.status = null;
      
      baseRequestAdmin
        .post("admin/kiem-tra-phieu-dat-lich", this.search)
        .then((res) => {
          if (res.data.status) {
            this.phieu = res.data.data;
            this.status = 1;
            this.$toast && this.$toast.success(res.data.message || "Tìm thấy thông tin lịch hẹn");
          } else {
            this.status = 0;
            this.$toast && this.$toast.error(res.data.message || "Không tìm thấy lịch hẹn");
          }
        })
        .catch((err) => {
          this.status = 0;
          try {
            const errors = err.response?.data?.errors;
            if (errors) {
              const errorList = Object.values(errors).flat();
              errorList.forEach((error) => {
                this.$toast && this.$toast.error(error);
              });
            } else {
              this.$toast && this.$toast.error(
                err.response?.data?.message || "Có lỗi xảy ra khi tra cứu"
              );
            }
          } catch (e) {
            this.$toast && this.$toast.error("Có lỗi xảy ra khi tra cứu");
          }
        })
        .finally(() => {
          this.loading = false;
        });
    },
    
    resetSearch() {
      this.search.ma_dat_lich = "";
      this.status = null;
      this.phieu = {};
    },
    
    printAppointment() {
      // Implement print functionality
      window.print();
    }
  },
};
</script>