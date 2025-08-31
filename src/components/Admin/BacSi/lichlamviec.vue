<template>
    <div class="row">
        <div class="col-lg-12">
            <div class="card radius-10 border-top border-0 border-3 border-info">
                <div class="card-header d-flex justify-content-between align-items-center">
                    <h4 class="mt-2">
                        <i class="bx bx-calendar-check me-2"></i>
                        Quản Lý Lịch Làm Việc
                    </h4>
                    <div>
                        <button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#themLichModal">
                            <i class="bx bx-plus me-1"></i>Thêm lịch làm việc
                        </button>
                        <button class="btn btn-success ms-2" data-bs-toggle="modal" data-bs-target="#taoNhieuNgayModal">
                            <i class="bx bx-calendar-plus me-1"></i>Tạo nhiều ngày
                        </button>
                    </div>
                </div>
                <div class="card-body">
                    <div class="row mb-3">
                        <div class="col-md-3">
                            <!-- Bộ lọc bác sĩ -->
                            <div class="card border-0 shadow-sm mb-4 mt-3">
                                <div class="card-header bg-info text-white">
                                    <h6 class="mb-0">
                                        <i class="bx bx-user me-1"></i>Lọc theo bác sĩ
                                    </h6>
                                </div>
                                <div class="card-body">
                                    <select class="form-select" v-model="filter_bac_si" required>
                                        <option v-for="value in list_bac_si" :key="value.id" :value="value.id">
                                            {{ value.ho_ten }}
                                        </option>
                                    </select>
                                </div>
                            </div>

                            <!-- Chú thích -->
                            <div class="card border-0 shadow-sm mb-4">
                                <div class="card-header bg-warning text-dark">
                                    <h6 class="mb-0">
                                        <i class="bx bx-info-circle me-1"></i>Chú thích
                                    </h6>
                                </div>
                                <div class="card-body">
                                    <div class="mb-2">
                                        <div class="d-flex align-items-center">
                                            <div class="bg-success rounded me-2" style="width: 16px; height: 16px;">
                                            </div>
                                            <small>Ca sáng (8:00 - 12:00)</small>
                                        </div>
                                    </div>
                                    <div class="mb-2">
                                        <div class="d-flex align-items-center">
                                            <div class="bg-info rounded me-2" style="width: 16px; height: 16px;"></div>
                                            <small>Ca chiều (13:00 - 17:00)</small>
                                        </div>
                                    </div>
                                    <div class="mb-2">
                                        <div class="d-flex align-items-center">
                                            <div class="bg-warning rounded me-2" style="width: 16px; height: 16px;">
                                            </div>
                                            <small>Ca tối (18:00 - 21:00)</small>
                                        </div>
                                    </div>
                                    <div>
                                        <div class="d-flex align-items-center">
                                            <div class="bg-secondary rounded me-2" style="width: 16px; height: 16px;">
                                            </div>
                                            <small>Đã khóa</small>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- Thống kê -->
                            <div class="card border-0 shadow-sm">
                                <div class="card-header bg-success text-white">
                                    <h6 class="mb-0">
                                        <i class="bx bx-bar-chart-alt-2 me-1"></i>Thống kê tháng
                                    </h6>
                                </div>
                                <div class="card-body">
                                    <div class="mb-2">
                                        <div class="d-flex justify-content-between">
                                            <span class="small">Tổng số ca:</span>
                                            <strong class="text-primary">2</strong>
                                        </div>
                                    </div>
                                    <div class="mb-2">
                                        <div class="d-flex justify-content-between">
                                            <span class="small">Ca sáng:</span>
                                            <strong class="text-success">1</strong>
                                        </div>
                                    </div>
                                    <div class="mb-2">
                                        <div class="d-flex justify-content-between">
                                            <span class="small">Ca chiều:</span>
                                            <strong class="text-info">1</strong>
                                        </div>
                                    </div>
                                    <div>
                                        <div class="d-flex justify-content-between">
                                            <span class="small">Ca tối:</span>
                                            <strong class="text-warning">0</strong>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Bảng danh sách lịch làm việc -->
                        <div class="col-md-9">
                            <div class="card border-0 shadow-sm">
                                <div class="card-header bg-light">
                                    <div class="d-flex justify-content-between align-items-center">
                                        <h6 class="mb-0">Danh sách lịch làm việc</h6>
                                        <div class="d-flex gap-2">
                                            <button class="btn btn-sm btn-outline-primary" v-on:click="page = 1; LoadDataLichLamViec()">
                                                <i class="bx bx-refresh me-1"></i>Làm mới
                                            </button>
                                        </div>
                                    </div>
                                </div>
                                <div class="card-body">
                                    <!-- Bộ lọc tìm kiếm -->
                                    <div class="row mb-3">
                                        <div class="col-md-3">
                                            <label class="form-label small">Từ ngày</label>
                                            <input type="date" class="form-control form-control-sm">
                                        </div>
                                        <div class="col-md-3">
                                            <label class="form-label small">Đến ngày</label>
                                            <input type="date" class="form-control form-control-sm">
                                        </div>
                                        <div class="col-md-3">
                                            <label class="form-label small">Từ khóa</label>
                                            <input type="text" class="form-control form-control-sm"
                                                placeholder="Tên bác sĩ...">
                                        </div>
                                        <div class="col-md-3">
                                            <label class="form-label small">&nbsp;</label>
                                            <button class="btn btn-primary btn-sm w-100">
                                                <i class="bx bx-search me-1"></i>Tìm kiếm
                                            </button>
                                        </div>
                                    </div>

                                    <!-- Bảng dữ liệu -->
                                    <div class="table-responsive">
                                        <table
                                            class="table table-striped table-hover table-bordered table-sm align-middle">
                                            <thead class="table-primary">
                                                <tr class="text-center text-nowrap align-middle">
                                                    <th>STT</th>
                                                    <th>Bác sĩ</th>
                                                    <th>Ngày làm việc</th>
                                                    <th>Thời gian</th>
                                                    <th>Trạng thái</th>
                                                    <th>Thao tác</th>
                                                </tr>
                                            </thead>
                                            <tbody>
                                                <tr v-if="!list_lich_lam_viec || list_lich_lam_viec.length === 0">
                                                    <td colspan="7" class="text-center py-4 text-muted">
                                                        <i class="bx bx-calendar-x font-35 d-block mb-2"></i>
                                                        Không có dữ liệu lịch làm việc
                                                    </td>
                                                </tr>
                                                <tr v-else v-for="(value, index) in paged_lich_lam_viec" :key="index">
                                                    <td class="text-center align-middle">{{ (page - 1) * per_page +
                                                        index + 1 }}</td>
                                                    <td class="align-middle">{{ value.ho_ten }}</td>
                                                    <td class="text-center text-nowrap">
                                                        <div>{{ value.ngay_lam_viec }}</div>
                                                    </td>
                                                    <td class="text-center text-nowrap">
                                                        <div>{{ value.thoi_gian_bat_dau }} - {{ value.thoi_gian_ket_thuc
                                                        }}</div>
                                                    </td>
                                                    <td class="text-center">
                                                        <span class="badge bg-success">Đang mở</span>
                                                    </td>
                                                    <td class="text-center align-middle">
                                                        <div class="d-flex justify-content-center">
                                                            <button class="btn btn-outline-primary me-2"
                                                                title="Xem chi tiết"
                                                                v-on:click="Object.assign(view_lich_lam_viec, value)"
                                                                data-bs-toggle="modal"
                                                                data-bs-target="#chiTietLichModal">
                                                                <i class="bx bx-show"></i>
                                                            </button>
                                                            <button class="btn btn-outline-warning me-2" title="Sửa"
                                                                v-on:click="Object.assign(edit_lich_lam_viec, value)"
                                                                data-bs-toggle="modal"
                                                                data-bs-target="#capNhatLichModal">
                                                                <i class="bx bx-edit"></i>
                                                            </button>
                                                            <button class="btn btn-outline-danger" title="Xóa"
                                                                v-on:click="Object.assign(delete_lich_lam_viec, value)"
                                                                data-bs-toggle="modal" data-bs-target="#xoaLichModal">
                                                                <i class="bx bx-trash"></i>
                                                            </button>
                                                        </div>
                                                    </td>
                                                </tr>
                                            </tbody>
                                        </table>
                                    </div>

                                    <!-- Phân trang -->
                                    <div class="d-flex justify-content-between align-items-center mt-3">
                                        <div class="text-muted">
                                            Hiển thị {{ list_lich_lam_viec.length === 0 ? 0 : ((page - 1) * per_page +
                                            1) }} -
                                            {{ Math.min(page * per_page, list_lich_lam_viec.length) }}
                                            của {{ list_lich_lam_viec.length }} kết quả
                                        </div>
                                        <nav>
                                            <ul class="pagination pagination-sm mb-0">
                                                <li class="page-item" :class="{ disabled: page === 1 }">
                                                    <a class="page-link" href="#"
                                                        @click.prevent="changePage(page - 1)"><i
                                                            class="bx bx-chevron-left"></i></a>
                                                </li>
                                                <li v-for="(p, i) in pageNumbers" :key="i" class="page-item"
                                                    :class="{ active: p === page, disabled: p === '...' }">
                                                    <a class="page-link" href="#"
                                                        @click.prevent="p !== '...' && changePage(p)">{{ p }}</a>
                                                </li>
                                                <li class="page-item" :class="{ disabled: page === totalPages }">
                                                    <a class="page-link" href="#"
                                                        @click.prevent="changePage(page + 1)"><i
                                                            class="bx bx-chevron-right"></i></a>
                                                </li>
                                            </ul>
                                        </nav>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Thêm/Cập Nhật Lịch Làm Việc -->
    <div class="modal fade" id="themLichModal" tabindex="-1">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header text-white bg-primary">
                    <h5 class="modal-title">
                        <i class="bx bx-calendar-plus me-2"></i>Thêm Lịch Làm Việc
                    </h5>
                    <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6">
                            <div class="mb-3">
                                <label class="form-label">Bác sĩ</label>
                                <select class="form-select" required>
                                    <option>-- Chọn bác sĩ --</option>
                                    <option>Bs. Nguyễn Văn A - Chuyên khoa Nội</option>
                                    <option>Bs. Trần Thị B - Chuyên khoa Nhi</option>
                                </select>
                            </div>
                            <div class="mb-3">
                                <label class="form-label">Ngày làm việc</label>
                                <input type="date" class="form-control" required>
                            </div>
                            <div class="row">
                                <div class="col-md-6">
                                    <div class="mb-3">
                                        <label class="form-label">Giờ bắt đầu</label>
                                        <input type="time" class="form-control" required>
                                    </div>
                                </div>
                                <div class="col-md-6">
                                    <div class="mb-3">
                                        <label class="form-label">Giờ kết thúc <span
                                                class="text-danger">*</span></label>
                                        <input type="time" class="form-control" required>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="mb-3">
                                <label class="form-label">Chia ca tự động</label>
                                <div class="form-check">
                                    <input class="form-check-input" type="checkbox" id="chiaCaTuDong">
                                    <label class="form-check-label" for="chiaCaTuDong">
                                        Bật chia ca tự động
                                    </label>
                                </div>
                            </div>
                            <div class="mb-3" id="thoiGianCa" style="display: none;">
                                <label class="form-label">Thời gian mỗi ca</label>
                                <select class="form-select">
                                    <option value="30">30 phút</option>
                                    <option value="45">45 phút</option>
                                    <option value="60">60 phút</option>
                                </select>
                            </div>
                            <div class="mb-3">
                                <label class="form-label">Ghi chú</label>
                                <textarea class="form-control" rows="3"
                                    placeholder="Ghi chú về lịch làm việc..."></textarea>
                            </div>
                        </div>
                    </div>

                    <!-- Xem trước ca được chia -->
                    <div class="alert alert-info" id="xemTruocCa" style="display: none;">
                        <h6 class="alert-heading">
                            <i class="bx bx-time me-1"></i>Xem trước các ca được chia:
                        </h6>
                        <div class="row" id="danhSachCa">
                            <!-- Sẽ được populate bằng JavaScript -->
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        <i class="bx bx-x me-1"></i>Đóng
                    </button>
                    <button type="button" class="btn btn-primary">
                        <i class='bx bx-save me-1'></i>Thêm mới
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Tạo Nhiều Ngày -->
    <div class="modal fade" id="taoNhieuNgayModal" tabindex="-1">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header text-white bg-success">
                    <h5 class="modal-title">
                        <i class="bx bx-calendar-week me-2"></i>Tạo Lịch Làm Việc Nhiều Ngày
                    </h5>
                    <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6">
                            <div class="mb-3">
                                <label class="form-label">Bác sĩ</label>
                                <select class="form-select" required>
                                    <option value="">-- Chọn bác sĩ --</option>
                                    <option>Bs. Nguyễn Văn A - Chuyên khoa Nội</option>
                                    <option>Bs. Trần Thị B - Chuyên khoa Nhi</option>
                                </select>
                            </div>
                            <div class="mb-3">
                                <label class="form-label">Từ ngày</label>
                                <input type="date" class="form-control" required>
                            </div>
                            <div class="mb-3">
                                <label class="form-label">Đến ngày</label>
                                <input type="date" class="form-control" required>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="mb-3">
                                <label class="form-label">Chọn các ngày trong tuần</label>
                                <div class="form-check">
                                    <input class="form-check-input" type="checkbox" id="thu2">
                                    <label class="form-check-label" for="thu2">Thứ 2</label>
                                </div>
                                <div class="form-check">
                                    <input class="form-check-input" type="checkbox" id="thu3">
                                    <label class="form-check-label" for="thu3">Thứ 3</label>
                                </div>
                                <div class="form-check">
                                    <input class="form-check-input" type="checkbox" id="thu4">
                                    <label class="form-check-label" for="thu4">Thứ 4</label>
                                </div>
                                <div class="form-check">
                                    <input class="form-check-input" type="checkbox" id="thu5">
                                    <label class="form-check-label" for="thu5">Thứ 5</label>
                                </div>
                                <div class="form-check">
                                    <input class="form-check-input" type="checkbox" id="thu6">
                                    <label class="form-check-label" for="thu6">Thứ 6</label>
                                </div>
                                <div class="form-check">
                                    <input class="form-check-input" type="checkbox" id="thu7">
                                    <label class="form-check-label" for="thu7">Thứ 7</label>
                                </div>
                                <div class="form-check">
                                    <input class="form-check-input" type="checkbox" id="chunhat">
                                    <label class="form-check-label" for="chunhat">Chủ nhật</label>
                                </div>
                            </div>
                            <div class="mb-3">
                                <label class="form-label">Ca làm việc</label>
                                <select class="form-select" required>
                                    <option value="">-- Chọn ca làm việc --</option>
                                    <option value="1">Ca sáng (8:00 - 12:00)</option>
                                    <option value="2">Ca chiều (13:00 - 17:00)</option>
                                    <option value="3">Ca tối (18:00 - 21:00)</option>
                                    <option value="4">Ca toàn ngày (8:00 - 17:00)</option>
                                </select>
                            </div>
                        </div>
                    </div>

                    <!-- Xem trước lịch được tạo -->
                    <div class="alert alert-success" id="xemTruocNhieuNgay" style="display: none;">
                        <h6 class="alert-heading">
                            <i class="bx bx-calendar-check me-1"></i>Xem trước lịch làm việc sẽ được tạo:
                        </h6>
                        <div class="table-responsive">
                            <table class="table table-sm table-bordered">
                                <thead class="table-light">
                                    <tr>
                                        <th>Ngày</th>
                                        <th>Thứ</th>
                                        <th>Ca</th>
                                        <th>Trạng thái</th>
                                    </tr>
                                </thead>
                                <tbody id="danhSachNhieuNgay">
                                    <!-- Sẽ được populate bằng JavaScript -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        <i class="bx bx-x me-1"></i>Đóng
                    </button>
                    <button type="button" class="btn btn-success">
                        <i class='bx bx-save me-1'></i>Tạo lịch làm việc
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Xem Chi Tiết Lịch -->
    <div class="modal fade" id="chiTietLichModal" tabindex="-1">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header bg-info text-white">
                    <h5 class="modal-title">
                        <i class="bx bx-calendar-detail me-2"></i>Chi Tiết Lịch Làm Việc
                    </h5>
                    <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6">
                            <h6 class="text-primary">Thông tin bác sĩ</h6>
                            <p><strong>Họ tên:</strong> Bs. Nguyễn Văn A</p>
                            <p><strong>Chuyên khoa:</strong> Nội khoa</p>
                            <p><strong>Phòng khám:</strong> Phòng 101</p>
                        </div>
                        <div class="col-md-6">
                            <h6 class="text-success">Thông tin lịch</h6>
                            <p><strong>Ngày:</strong> 01/03/2024</p>
                            <p><strong>Ca:</strong> Ca sáng (8:00 - 12:00)</p>
                            <p><strong>Trạng thái:</strong> <span class="badge bg-success">Đang mở</span></p>
                        </div>
                    </div>

                    <hr>

                    <h6 class="text-info">Danh sách ca khám</h6>
                    <div class="table-responsive">
                        <table class="table table-sm table-bordered">
                            <thead class="table-light">
                                <tr>
                                    <th>Thời gian</th>
                                    <th>Trạng thái</th>
                                    <th>Ghi chú</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td>8:00 - 8:30</td>
                                    <td><span class="badge bg-success">Trống</span></td>
                                    <td>-</td>
                                </tr>
                                <tr>
                                    <td>8:30 - 9:00</td>
                                    <td><span class="badge bg-warning">Đã đặt</span></td>
                                    <td>Bệnh nhân: Nguyễn Thị X</td>
                                </tr>
                                <tr>
                                    <td>9:00 - 9:30</td>
                                    <td><span class="badge bg-success">Trống</span></td>
                                    <td>-</td>
                                </tr>
                                <tr>
                                    <td>9:30 - 10:00</td>
                                    <td><span class="badge bg-success">Trống</span></td>
                                    <td>-</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button type="button" class="btn btn-warning">
                        <i class="bx bx-edit me-1"></i>Sửa
                    </button>
                    <button type="button" class="btn btn-danger">
                        <i class="bx bx-trash me-1"></i>Xóa
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Xem Chi Tiết Lịch Làm Việc -->
    <div class="modal fade" id="viewLichModal" tabindex="-1">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header bg-info text-white">
                    <h5 class="modal-title">
                        <i class="bx bx-calendar-detail me-2"></i>Chi Tiết Lịch Làm Việc
                    </h5>
                    <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6">
                            <h6 class="text-primary border-bottom pb-2">
                                <i class="bx bx-user me-1"></i>Thông tin bác sĩ
                            </h6>
                            <div class="mb-3">
                                <label class="form-label fw-bold">Họ tên:</label>
                                <p class="mb-0">Bs. Nguyễn Văn A</p>
                            </div>
                            <div class="mb-3">
                                <label class="form-label fw-bold">Chức danh:</label>
                                <p class="mb-0">Chuyên khoa Nội</p>
                            </div>
                            <div class="mb-3">
                                <label class="form-label fw-bold">ID bác sĩ:</label>
                                <p class="mb-0">1</p>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <h6 class="text-success border-bottom pb-2">
                                <i class="bx bx-calendar me-1"></i>Thông tin lịch làm việc
                            </h6>
                            <div class="mb-3">
                                <label class="form-label fw-bold">Ngày làm việc:</label>
                                <p class="mb-0">01/09/2025 <span class="badge bg-secondary ms-2">Thứ 2</span></p>
                            </div>
                            <div class="mb-3">
                                <label class="form-label fw-bold">Thời gian:</label>
                                <p class="mb-0">
                                    <span class="badge bg-info">08:00:00</span>
                                    <span class="text-muted mx-2">đến</span>
                                    <span class="badge bg-warning">12:00:00</span>
                                </p>
                            </div>
                            <div class="mb-3">
                                <label class="form-label fw-bold">Ca làm việc:</label>
                                <p class="mb-0">
                                    <span class="badge bg-success">Ca sáng</span>
                                </p>
                            </div>
                        </div>
                    </div>

                    <hr>

                    <div class="row">
                        <div class="col-12">
                            <h6 class="text-info border-bottom pb-2">
                                <i class="bx bx-time me-1"></i>Thông tin chi tiết
                            </h6>
                            <div class="row">
                                <div class="col-md-6">
                                    <div class="mb-3">
                                        <label class="form-label fw-bold">ID lịch:</label>
                                        <p class="mb-0">101</p>
                                    </div>
                                    <div class="mb-3">
                                        <label class="form-label fw-bold">Ngày tạo:</label>
                                        <p class="mb-0">25/08/2025</p>
                                    </div>
                                </div>
                                <div class="col-md-6">
                                    <div class="mb-3">
                                        <label class="form-label fw-bold">Ngày cập nhật:</label>
                                        <p class="mb-0">26/08/2025</p>
                                    </div>
                                    <div class="mb-3">
                                        <label class="form-label fw-bold">Trạng thái:</label>
                                        <p class="mb-0">
                                            <span class="badge bg-success">Đang mở</span>
                                        </p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        <i class="bx bx-x me-1"></i>Đóng
                    </button>
                    <button type="button" class="btn btn-warning">
                        <i class="bx bx-edit me-1"></i>Sửa
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Sửa Lịch Làm Việc -->
    <div class="modal fade" id="capNhatLichModal" tabindex="-1">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header bg-warning text-dark">
                    <h5 class="modal-title">
                        <i class="bx bx-edit me-2"></i>Cập Nhật Lịch Làm Việc <b>{{ edit_lich_lam_viec.ho_ten }}</b>
                    </h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="row">
                        <div class="col-md-6">
                            <div class="mb-3">
                                <label class="form-label">Bác sĩ</label>
                                <select class="form-select" v-model="edit_lich_lam_viec.id_bac_si" required>
                                    <option v-for="value in list_lich_lam_viec" :key="value.id" :value="value.id">
                                        {{ value.ho_ten }} - {{ value.chuc_danh }}
                                    </option>
                                </select>
                            </div>
                            <div class="mb-3">
                                <label class="form-label">Ngày làm việc</label>
                                <input type="date" class="form-control" required
                                    v-model="edit_lich_lam_viec.ngay_lam_viec">
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="mb-3">
                                <label class="form-label">Giờ bắt đầu</label>
                                <input type="time" class="form-control" required
                                    v-model="edit_lich_lam_viec.thoi_gian_bat_dau">
                            </div>
                            <div class="mb-3">
                                <label class="form-label">Giờ kết thúc</label>
                                <input type="time" class="form-control" required
                                    v-model="edit_lich_lam_viec.thoi_gian_ket_thuc">
                            </div>
                        </div>
                    </div>

                    <div class="alert alert-info">
                        <i class="bx bx-info-circle me-2"></i>
                        <strong>Lưu ý:</strong> Khi cập nhật lịch làm việc, hệ thống sẽ kiểm tra xem có trùng với lịch
                        hẹn
                        hoặc lịch làm việc khác không.
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        <i class="bx bx-x me-1"></i>Đóng
                    </button>
                    <button type="button" class="btn btn-warning">
                        <i class='bx bx-save me-1'></i>Cập Nhật
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Xóa Lịch -->
    <div class="modal fade" id="xoaLichModal" tabindex="-1">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Xóa Lịch Làm Việc</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="alert alert-danger border-0 bg-danger alert-dismissible fade show py-2">
                        <div class="d-flex align-items-center">
                            <div class="font-35 text-white"><i class="bx bxs-message-square-x"></i></div>
                            <div class="ms-3">
                                <h6 class="mb-0 text-white">Cảnh Báo!</h6>
                                <div class="text-white">Bạn có chắc chắn xóa lịch làm việc này không!</div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button type="button" class="btn btn-danger">
                        Xác Nhận
                    </button>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import baseRequestAdmin from '../../../core/baseRequestAdmin';

export default {
    data() {
        return {
            list_lich_lam_viec: [],
            list_bac_si: [],

            view_lich_lam_viec: {},
            edit_lich_lam_viec: {},
            delete_lich_lam_viec: {},

            page: 1,
            per_page: 50
        }
    },
    computed: {
        totalPages() {
            return Math.max(1, Math.ceil(this.list_lich_lam_viec.length / this.per_page));
        },
        paged_lich_lam_viec() {
            const start = (this.page - 1) * this.per_page;
            return this.list_lich_lam_viec.slice(start, start + this.per_page);
        },
        pageNumbers() {
            const pages = [];
            const total = this.totalPages;
            const current = this.page;
            if (total <= 7) {
                for (let i = 1; i <= total; i++) pages.push(i);
                return pages;
            }
            pages.push(1);
            if (current > 4) pages.push('...');
            const start = Math.max(2, current - 1);
            const end = Math.min(total - 1, current + 1);
            for (let i = start; i <= end; i++) pages.push(i);
            if (current < total - 3) pages.push('...');
            pages.push(total);
            return pages;
        }
    },
    mounted() {
        this.LoadDataLichLamViec();
        this.LoadDataBacSi();
    },
    methods: {
        changePage(p) {
            if (p < 1) return;
            const max = this.totalPages;
            if (p > max) return;
            this.page = p;
        },
        LoadDataBacSi() {
            baseRequestAdmin.get('admin/bac-si/data')
                .then((res) => {
                    this.list_bac_si = res.data.data;
                })
                .catch((res) => {
                    const list = Object.values(res.response.data.errors);
                    list.forEach((v) => {
                        this.$toast.error(v[0]);
                    });
                });
        },
        LoadDataLichLamViec() {
            baseRequestAdmin.get('admin/lich-lam-viec/data')
                .then((res) => {
                    if (res.data.status) {
                        this.list_lich_lam_viec = res.data.data;
                    }
                })
                .catch((res) => {
                    const list = Object.values(res.response.data.errors);
                    list.forEach((v) => {
                        this.$toast.error(v[0]);
                    });
                });

        }
    },


}
</script>
<style></style>