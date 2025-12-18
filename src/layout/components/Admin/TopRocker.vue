<template>
  <header>
    <div class="topbar d-flex align-items-center">
      <nav class="navbar navbar-expand">
        <!-- Logo -->
        <div class="topbar-logo-header d-flex align-items-center">
          <div>
            <img src="../../../assets/images/logo-icon.png" class="logo-icon" alt="logo icon">
          </div>
          <div>
            <h4 class="logo-text">Admin</h4>
          </div>
        </div>

        <div class="mobile-toggle-menu"><i class='bx bx-menu'></i></div>

        <!-- Top menu -->
        <div class="top-menu ms-auto">
          <ul class="navbar-nav align-items-center">
            <!-- Notification icons etc. -->
            <!-- (giữ nguyên phần dropdown thông báo & message nếu cần) -->
          </ul>
        </div>

        <!-- User Box -->
        <div class="user-box dropdown">
          <a class="d-flex align-items-center nav-link dropdown-toggle dropdown-toggle-nocaret" href="#"
             role="button" data-bs-toggle="dropdown" aria-expanded="false">
            <img
              :src="userProfile?.hinh_anh || '../../../assets/images/avatars/avatar-1.png'"
              class="user-img"
              alt="user avatar"
            >
            <div class="user-info ps-3">
              <p class="user-name mb-0">{{ userProfile?.ho_ten || 'Admin' }}</p>
              <p class="designattion mb-0">{{ userProfile?.ten_chuc_vu || '' }}</p>
            </div>
          </a>
          <ul class="dropdown-menu dropdown-menu-end">
            <router-link to="/admin/profile">
              <li>
                <a class="dropdown-item" href="javascript:;">
                  <i class="bx bx-user"></i><span>Thông tin cá nhân</span>
                </a>
              </li>
            </router-link>
            <li>
              <a class="dropdown-item" href="javascript:;" @click="logout()">
                <i class='bx bx-log-out'></i><span>Đăng xuất</span>
              </a>
            </li>
            <li>
              <div class="dropdown-divider mb-0"></div>
            </li>
          </ul>
        </div>
      </nav>
    </div>
  </header>
</template>

<script>
import baseRequestAdmin from '../../../core/baseRequestAdmin';

export default {
  data() {
    return {
      userProfile: null,
      errorMessage: ''
    };
  },
  mounted() {
    this.loadUserProfile();
  },
  methods: {
    async loadUserProfile() {
      try {
        const res = await baseRequestAdmin.get('admin/profile/data', {
          headers: {
            Authorization: "Bearer " + localStorage.getItem("token_admin")
          }
        });

        if (res.data.status) {
          this.userProfile = res.data.data;
          this.errorMessage = '';
        } else {
          // Nếu backend trả về status = false (không có quyền)
          this.userProfile = null;
          this.errorMessage = res.data.message || 'Bạn không có quyền truy cập';
          this.$toast.error(this.errorMessage);
        }
      } catch (err) {
        console.error('Lỗi khi load user profile:', err);
        this.userProfile = null;
        if (err.response && err.response.data && err.response.data.errors) {
          const listErr = err.response.data.errors;
          Object.values(listErr).forEach(error => this.$toast.error(error[0]));
        } else {
          this.$toast.error('Không thể tải thông tin người dùng');
        }
      }
    },

    async logout() {
      try {
        const res = await baseRequestAdmin.post('admin/logout', {}, {
          headers: {
            Authorization: "Bearer " + localStorage.getItem("token_admin")
          }
        });

        if (res.data.status) {
          localStorage.removeItem('token_admin');
          localStorage.removeItem('ho_ten_admin');
          this.$toast.success(res.data.message);
          this.$router.push('/admin/login');
        }
      } catch (err) {
        if (err.response && err.response.data && err.response.data.errors) {
          const listErr = err.response.data.errors;
          Object.values(listErr).forEach(error => this.$toast.error(error[0]));
        } else {
          this.$toast.error('Đăng xuất thất bại');
        }
      }
    }
  },
  watch: {
    '$route'() {
      this.loadUserProfile();
    }
  }
};
</script>

<style scoped>
.user-img {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}
</style>
