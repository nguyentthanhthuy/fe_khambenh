<template>
    <!-- Hero Section -->
    <div class="bg-gradient-primary text-white py-5 mb-5">
        <div class="container">
            <div class="row align-items-center">
                <div class="col-lg-8">
                    <div class="d-flex align-items-center">
                        <div class="bg-white bg-opacity-20 rounded-4 p-4 me-4">
                            <i class="fa-solid fa-calendar-check fs-2"></i>
                        </div>
                        <div>
                            <h1 class="display-6 fw-bold mb-2">Lịch Hẹn Của Bạn</h1>
                            <p class="fs-5 mb-0 opacity-75">Theo dõi và quản lý tất cả cuộc hẹn khám bệnh</p>
                        </div>
                    </div>
                </div>
                <div class="col-lg-4 text-end">
                    <div class="bg-white bg-opacity-10 rounded-3 p-3 d-inline-block">
                        <div class="fs-3 fw-bold">{{ appointments.length }}</div>
                        <div class="small opacity-75">Tổng lịch hẹn</div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="container mb-5">
        <div class="row g-4">
            <div class="col-xl-4 col-lg-6" v-for="item in appointments" :key="item.id">
                <div class="card border-0 shadow-lg hover-lift h-100" :class="getCardClass(item.tinh_trang)">
                    <!-- Card Header with Gradient -->
                    <div class="card-header border-0 text-white position-relative overflow-hidden" :class="getHeaderClass(item.tinh_trang)">
                        <div class="row align-items-center">
                            <div class="col">
                                <div class="d-flex align-items-center">
                                    <div class="avatar avatar-lg bg-white bg-opacity-20 rounded-circle me-3">
                                        <i class="fa-solid fa-user-doctor fs-4"></i>
                                    </div>
                                    <div>
                                        <h6 class="mb-0 fw-bold">{{ item.ho_ten_bac_si }}</h6>
                                        <small class="opacity-75">Bác sĩ chuyên khoa</small>
                                    </div>
                                </div>
                            </div>
                            <div class="col-auto">
                                <span class="badge bg-white text-dark fw-semibold">{{ statusText(item.tinh_trang) }}</span>
                            </div>
                        </div>
                        <!-- Decorative elements -->
                        <div class="position-absolute top-0 end-0 mt-n2 me-n2 opacity-10">
                            <i class="fa-solid fa-stethoscope" style="font-size: 4rem;"></i>
                        </div>
                    </div>

                    <!-- Card Body -->
                    <div class="card-body p-4">
                        <div class="row g-3 mb-4">
                            <div class="col-12">
                                <div class="d-flex align-items-center p-3 bg-light rounded-3">
                                    <div class="flex-shrink-0">
                                        <div class="bg-primary bg-opacity-10 rounded-circle p-2">
                                            <i class="fa-solid fa-calendar-days text-primary"></i>
                                        </div>
                                    </div>
                                    <div class="flex-grow-1 ms-3">
                                        <div class="fw-semibold text-dark">Ngày khám</div>
                                        <div class="text-primary fw-bold">{{ item.ngay }}</div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="col-12">
                                <div class="d-flex align-items-center p-3 bg-light rounded-3">
                                    <div class="flex-shrink-0">
                                        <div class="bg-success bg-opacity-10 rounded-circle p-2">
                                            <i class="fa-solid fa-clock text-success"></i>
                                        </div>
                                    </div>
                                    <div class="flex-grow-1 ms-3">
                                        <div class="fw-semibold text-dark">Thời gian</div>
                                        <div class="text-success fw-bold">{{ item.gio_bat_dau }} - {{ item.gio_ket_thuc }}</div>
                                    </div>
                                </div>
                            </div>

                            <div class="col-12">
                                <div class="d-flex align-items-center p-3 bg-light rounded-3">
                                    <div class="flex-shrink-0">
                                        <div class="bg-info bg-opacity-10 rounded-circle p-2">
                                            <i class="fa-solid fa-hospital text-info"></i>
                                        </div>
                                    </div>
                                    <div class="flex-grow-1 ms-3">
                                        <div class="fw-semibold text-dark">Địa điểm</div>
                                        <div class="text-info fw-bold">{{ item.ten_phong_kham }}</div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Action Buttons -->
                        <div class="d-grid gap-2" v-if="item.tinh_trang !== -1">
                            <button class="btn btn-outline-danger" v-if="item.tinh_trang === 0">
                                <i class="fa-solid fa-times me-2"></i>Hủy lịch hẹn
                            </button>
                            <button class="btn btn-primary" v-if="item.tinh_trang === 1">
                                <i class="fa-solid fa-info-circle me-2"></i>Xem chi tiết
                            </button>
                        </div>
                        <div class="text-center text-muted" v-else>
                            <i class="fa-solid fa-ban me-1"></i>Lịch hẹn đã hủy
                        </div>
                    </div>
                </div>
            </div>

            <!-- Empty State -->
            <div class="col-12" v-if="appointments.length === 0">
                <div class="text-center py-5">
                    <div class="mb-4">
                        <div class="bg-light rounded-circle p-5 d-inline-flex mb-4">
                            <i class="fa-solid fa-calendar-xmark text-muted" style="font-size: 3rem;"></i>
                        </div>
                        <h3 class="fw-bold text-dark mb-3">Chưa có lịch hẹn nào</h3>
                        <p class="text-muted fs-5 mb-4 mx-auto" style="max-width: 500px;">
                            Bạn chưa đặt bất kỳ lịch khám nào. Hãy đặt lịch để được các bác sĩ chuyên khoa tư vấn và chăm sóc sức khỏe.
                        </p>
                        <a href="/" class="btn btn-primary btn-lg px-5">
                            <i class="fa-solid fa-plus me-2"></i>Đặt lịch khám ngay
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
<script>

export default {
    data() {
        return {
            appointments: [
                { id: 1, ngay: '18/09/2025', ho_ten_bac_si: 'BS. Nguyễn Văn A', gio_bat_dau: '08:00', gio_ket_thuc: '08:30', ten_phong_kham: 'PK Trung Tâm', tinh_trang: 1 },
                { id: 2, ngay: '19/09/2025', ho_ten_bac_si: 'BS. Trần Thị B', gio_bat_dau: '09:00', gio_ket_thuc: '09:30', ten_phong_kham: 'PK Quận 1', tinh_trang: 0 },
                { id: 3, ngay: '21/09/2025', ho_ten_bac_si: 'BS. Lê Văn C', gio_bat_dau: '14:00', gio_ket_thuc: '14:30', ten_phong_kham: 'PK Quận 7', tinh_trang: -1 },
            ],
        };
    },
    methods: {
        // View tĩnh: không gọi API, chỉ hiển thị dữ liệu mẫu
        getCardClass(status) {
            // Không cần thêm class đặc biệt, sử dụng default
            return '';
        },
        getHeaderClass(status) {
            switch (status) {
                case 1: // Đã xác nhận
                    return 'bg-gradient-success';
                case 0: // Chờ xác nhận  
                    return 'bg-gradient-warning';
                case -1: // Đã hủy
                    return 'bg-gradient-secondary';
                default:
                    return 'bg-gradient-primary';
            }
        },
        statusClass(status) {
            switch (status) {
                case 'confirmed':
                case 1:
                    return 'bg-success';
                case 'pending':
                case 0:
                    return 'bg-warning text-dark';
                case 'cancelled':
                case -1:
                    return 'bg-secondary';
                default:
                    return 'bg-light text-dark';
            }
        },
        statusText(status) {
            switch (status) {
                case 'confirmed':
                case 1:
                    return 'Đã xác nhận';
                case 'pending':
                case 0:
                    return 'Chờ xác nhận';
                case 'cancelled':
                case -1:
                    return 'Đã hủy';
                default:
                    return 'Không rõ';
            }
        }
    }
}
</script>
<style scoped>
.bg-gradient-primary {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.bg-gradient-success {
    background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
}

.bg-gradient-warning {
    background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
}

.bg-gradient-secondary {
    background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
}

.hover-lift {
    transition: all 0.3s ease;
}

.hover-lift:hover {
    transform: translateY(-5px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.1) !important;
}

.avatar {
    width: 50px;
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.avatar-lg {
    width: 60px;
    height: 60px;
}
</style>