<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1231.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612313-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612313-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612313-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Nhà thuốc (`HospitalPrinter.exe` — In phiếu KCB):** **Quản lý in toa** → **In phiếu KCB** (`FrmInPhieuKCB`) → nút riêng **`Thu phí / In PT`** (góc trên bên trái cụm nút chức năng) hoặc dòng menu phụ **`Mở Thu phí nhà thuốc (In PT / HĐĐT)`** trong nút **`In toa thuốc + Mẫu BHYT ▼`**.
  - **Nhà thuốc (`HospitalPrinter.exe` — Xuất bán lẻ):** **Xuất bán lẻ** (`FrmXKXuatBL`) → nút riêng **`Mở Thu phí / In PT & HĐĐT`** (đặt gọn tại ô `qrStatus` ẩn khi bật `V_BanLe_MoVienPhiKhiIn > 0`).
  - **Màn hình đích (`FrmCPhiBenhNhan` — Thu phí nhà thuốc):** Mở ở chế độ **`ViewOrReprint`** (`Status.Xem`), tự khóa đúng `1/1` bệnh nhân, tự chọn đúng phiếu thu nhà thuốc (`nhathuoc = 1`, ưu tiên khớp chính xác `ExistingSoCtVp` ở bán lẻ, không nhầm phiếu viện phí `nhathuoc = 0`), sáng sẵn 1-click **`In`**, link **`phieuthutuin`**, **`Lập hóa đơn điện tử`**, **`Lập và In hóa đơn điện tử`**, **`Xem QR`**, **`Thuốc NT`**, **`Xóa`**.
- **Mục đích nghiệp vụ (`YEUCAU#1167#issuecomment-75458` · `PA 2` · `PR #933`):**
  1. Cho phép nhân viên nhà thuốc mở lại màn hình **Thu phí nhà thuốc** trực tiếp từ `HospitalPrinter.exe` sau khi đã thu tiền và đóng form, để in lại phiếu thu có **mã tra cứu HĐĐT** (như `PF6XP37WCU`) hoặc lập HĐĐT mà không phải mở `Fees.exe` độc lập.
  2. **An toàn tuyệt đối chế độ xem/in lại (`ViewOrReprint`):** Không bao giờ tự gọi `btnThuocNT` hay `btnLuu` (kể cả Mode `2` và kể cả khi BN còn toa chưa thu — chỉ hiển thị chú thích nhẹ trên banner), không tự bật popup QR trên máy 1 màn hình, giữ nguyên `100%` nút **`Lập hóa đơn`** cũ (`btnLapHD` / `ctrlbtn.btnWord` → `XFrmVPNhaThuoc`) và hành vi nút **`In`** (`btnIn` / `btnInan`).
  3. **Mặc định ẩn an toàn:** Ẩn hoàn toàn (`Visible = false`) cả nút lẫn dòng menu khi `V_BanLe_MoVienPhiKhiIn = 0` (Mode `0`) hoặc chạy chế độ **Khoa Dược**; **`Fees.exe` độc lập** giữ nguyên `100%` SQL và thao tác tìm kiếm tự do.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (không tạo/sửa bảng, cột, index hay tham số mới — tái dùng `V_BanLe_MoVienPhiKhiIn` sẵn có; tương thích PostgreSQL `9.4+`).
- **Bảng phiên bản tương thích (DAG 6 repo):**

| Tầng | Module | Tập tin | Phiên bản cũ | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.XForms` | `OTH.XForms.dll` | `1.26.1231.2` | **`1.26.1231.3`** |
| 2 | `HosFees` | `HosFees.dll` | `3.26.1231.1` | **`3.26.1231.2`** |
| 3 | `Fees` | `Fees.exe` | `3.26.1231.2` | **`3.26.1231.3`** |
| 4 | `HosPrinter.BangKe` | `HosPrinter.BangKe.dll` | `3.26.1230.1` | **`3.26.1231.0`** |
| 5 | `HosPrinter` | `HosPrinter.dll` | `3.26.1231.1` | **`3.26.1231.2`** |
| 6 | `Printer` | `HospitalPrinter.exe` | `3.26.1231.5` | **`3.26.1231.6`** |

- **Tài liệu hướng dẫn:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Mo-form-Vien-phi-khi-nhan-In-Nha-thuoc-YEUCAU-1167)

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Fees] Đóng gói phát hành đồng bộ `Fees.exe v.3.26.1231.3` cùng `OTH.XForms.dll v.1.26.1231.3` và `HosFees.dll v.3.26.1231.2`: hỗ trợ mở lại màn hình Thu phí nhà thuốc an toàn ở chế độ `ViewOrReprint` (`Status.Xem`, tự chọn phiếu thu `nhathuoc = 1`, `0` auto-save, `0` auto-popup QR); giữ nguyên 100% chế độ `Fees.exe` độc lập (`PA 2` · `YEUCAU#1167#issuecomment-75458`).
- 🐛: Khắc phục bất tiện không thể mở lại màn hình Thu phí nhà thuốc từ Printer sau khi đã lập phiếu thu và đóng form (để in lại phiếu thu có mã tra cứu HĐĐT hoặc lập HĐĐT); chặn triệt để nguy cơ tự lưu trùng ở Mode `2` và auto-popup QR khi mở ở chế độ `ViewOrReprint`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1167
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/933
- 📗: `Zero-DDL 100%` (PostgreSQL `9.4+`). Kiểm chứng `EXPLAIN (ANALYZE, BUFFERS)` đạt `0 Seq Scan` (`pshdxn_idx3` `1.062 ms`, `idx_thuchi_mabn_makb` `0.251 ms`, `psdangky_idx1` `0.053 ms`/`0.042 ms`); live SQL trace xác nhận `0` truy vấn `current.thuchi` khi cuộn/chuyển dòng lưới (`0` N+1).
- 📕: Đã review độc lập chỉ-đọc (`0 P0 / 0 P1`), MSBuild Release `6/6` project `0` lỗi, Unit Tests `15/15 PASS`, kiểm chứng E2E WinForms `6` kịch bản trên `tmp_repro_yc1167_reopen_407` (`eInvoiceMode="block"`, `0% PII`, `11/11` ảnh S3 `HTTP 200`):

![Đối chiếu TRƯỚC / SAU sửa — Nút Thu phí / In PT & mở lại đúng phiếu thu NB7.00007/12 (YEUCAU#1167 PA 2)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311418-1556_compare_before_after_yc1167_407.png)

![Case 1 (TRƯỚC sửa v.3.26.1231.4): FrmInPhieuKCB không có nút mở lại Thu phí nhà thuốc khi đã thu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1544_case1_before_frminphieukcb.png)

![Case 2A (SAU sửa Mode 1): Nút Thu phí / In PT tại (20,12) & dòng menu Mở Thu phí nhà thuốc (In PT / HĐĐT)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1545_case2_after_frminphieukcb.png)

![Case 2B (SAU sửa Mode 1): FrmCPhiBenhNhan khóa 1/1 BN, tự chọn đúng NB7.00007/12 (nhathuoc=1), 0 auto-QR popup](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1547_case2_after_frmcphibenhnhan.png)

![Case 3A (SAU sửa FrmXKXuatBL): Nút Mở Thu phí / In PT & HĐĐT đặt gọn tại vị trí qrStatus ẩn](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1550_case3_after_frmxkxuatbl.png)

![Case 3B (SAU sửa FrmXKXuatBL): Mở lại focus đúng phiếu thu bán lẻ NB7.00003/12 qua ExistingSoCtVp](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1549_case3_after_xbl_frmcphibenhnhan.png)

![Case 4 (Biên Mode 2 đã thu): Mở lại an toàn ở Status.Xem, COUNT(thuchi) không đổi, 0 auto-save, 0 auto-QR popup](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1551_case4_mode2_reopen.png)

![Case 5A (Biên hỗn hợp Mode 2): Đã có PT + còn toa mới chưa thu — giữ Status.Xem, banner nhắc nhẹ, Thuốc NT sáng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1552_case5_mixed_view_banner.png)

![Case 5B (Biên hỗn hợp sau thu thêm): Bấm Thuốc NT → Lưu → đóng form đồng bộ dathu=1 trên FrmInPhieuKCB](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612311419-1553_case5_mixed_after_collect.png)

![Case 6A (Hồi quy Mode 0): Ẩn hoàn toàn nút Thu phí / In PT & dòng menu mới, giữ nguyên btnLapHD](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612311419-1554_case6a_mode0_frminphieukcb.png)

![Case 6C (Hồi quy Fees.exe độc lập): Mở tự do nhiều BN, giữ nguyên 100% SQL và hành vi gốc](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612311419-1555_case6c_fees_standalone.png)

## [v.3.26.1231.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612312-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612312-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612312-NasDHSolutions.json)</sup></sup></sub>
- ✨: Fees (viện phí): phát hành cùng `DH.ChuKySo.dll` 24.26.1231.0 - khung chữ ký Viettel MySign trên phiếu hiện theo cấu hình của đơn vị: ảnh chữ ký nhân viên (bên trái, bên phải hoặc phía trên), người ký, chức danh, ngày ký, viền, dấu tích.
- 🐛: Ký PDF 1 người bằng Viettel MySign không kèm metadata nay ghi đúng mã nhân viên của người ký.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/316
- 📗: Không thêm bảng, cột.
- 📕: Cần `DH.ChuKySo.dll` 24.26.1231.0 và dịch vụ ký số Go 1.26.1231.2 trở lên. Cấu hình tại HospitalAdmin, chưa cấu hình thì khung ký giữ như cũ. Hướng dẫn: [Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md))
  - ![Ô chữ ký mẫu theo 4 lựa chọn](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-khungkyviettel-o-chu-ky-mau.png)
  - ![Chữ ký trên PDF - máy chủ Viettel giả lập](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukysogo-khungkyviettel-pdf-da-ky.png)

## [v.3.26.1231.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612311-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Vị trí trên phần mềm (UI HIS):** `Fees.exe` → **Hóa đơn điện tử** → **Đồng bộ hóa đơn cuối ngày** (`Vnpt/XFrmSync`) → nút **`Đồng bộ hóa đơn đang chọn`**, và `FrmCPhiBenhNhan` (phiếu thu viện phí `nhathuoc = 0` giữ nguyên 100% hành vi).
- **Mục đích (`LOI#1167` · PA 2 Zero-DDL):** Đóng gói phát hành `Fees.exe` đồng bộ toàn chuỗi DAG (`OTH.Adapter.dll v.1.26.1231.1` → `OTH.XForms.v.1.1.dll v.1.26.1231.0` → `OTH.XForms.dll v.1.26.1231.1` → `HosFees.dll v.3.26.1231.1`). Khắc phục triệt để lỗi đồng bộ hóa đơn điện tử nhà thuốc VNPT bị gom 1 dòng theo lý do thu khi cấu hình **`Chi tiết hàng hóa với VAT chung`** (`UseDetailByCommonVat`, `CommonVat <= 0`) hoặc **`VAT nhập trên danh mục thuốc`** (`UseDetailByVatDmthuoc`, đơn có ≥1 thuốc `vatnhap <= 0`).
- **Mặc định bật/tắt & yêu cầu CSDL:** Tự động áp dụng theo cấu hình `current.coderun` (`code = 'hddt_allhisoption'`) sẵn có của đơn vị. **`Zero-DDL 100%`** (PostgreSQL `9.4+`).
- **Tài liệu hướng dẫn (Wiki):** https://i.dh-his.com/dh-assets/dh-huong-dan
---
### Phần 2 — Chi tiết thay đổi
- ✨: `[OTH.Adapter]` Tách pure helper `ApiHddt.TinhTienChiTietSanPhamVnpt` bảo toàn bất biến `Total + VATAmount == Math.Round(thanhtien, numSole)` khi lập hóa đơn điện tử nhà thuốc VNPT.
- 🐛: `[OTH.Adapter]` Sửa lỗi `ApiVnpt.Convert.cs` gán nhầm `thanhtien_thue = thanhtien` khi `vatnhap <= 0` làm nhân đôi `Amount` và kích hoạt fallback gom 1 dòng; bỏ rào cứng `thuchi.nhathuoc != 1` để các phiếu `UseNoDetail`/`NoUseHoahao` có `VATRate > 0` tính đúng `VATAmount`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1167
- 📗: `Zero-DDL 100%` (PostgreSQL `9.4+`), `EXPLAIN (ANALYZE, BUFFERS)` `0.341 ms`, `0` Seq Scan.
- 📕: Thực hiện theo mô tả [SỬA LỖI LẬP HÓA ĐƠN ĐIỆN TỬ NHÀ THUỐC VNPT KHÔNG THEO CẤU HÌNH CHI TIẾT HÀNG HÓA (PA 2 ZERO-DDL)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-sua-loi-lap-hddt-nha-thuoc-vnpt-chi-tiet-hang-hoa.md). Đã kiểm thử E2E thực địa qua MCP `dh-his-bridge` (`0% PII`, `synchddt = 0`, `sobl_hddt IS NULL`):
![LOI#1167 — Đối chiếu Trước / Sau sửa trên HospitalPrinter.exe (XFrmVPNhaThuoc)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1167/202612310109-398_debug-image-printer-xfrmvpnhathuoc-before-after-compare.png)
![LOI#1167 — Kiểm chứng biên UseDetailByVatDmthuoc và Đồng bộ cuối ngày trên Fees.exe (Vnpt/XFrmSync)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1167/202612310109-399_debug-image-fees-printer-case3-vatdmthuoc-xfrmsync.png)

## [v.3.26.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612310-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Nhà thuốc (`HospitalPrinter.exe`):** **Quản lý in toa** → **In phiếu KCB** (`FrmInPhieuKCB`) → **Bệnh án Ng.Trú** (`rdoBANT`) / **KCB ngoại trú** → **In toa thuốc + Mẫu BHYT** (`btnIn`); hoặc **Xuất bán lẻ** (`FrmXKXuatBL`) → **In** (`btnInan`) mở thẳng `FrmCPhiBenhNhan` [Khóa đúng 1 bệnh nhân] theo cấu hình `V_BanLe_MoVienPhiKhiIn`.
  - **Viện phí độc lập (`Fees.exe`):** **Thu phí ngoại trú / Nhà thuốc** (`FrmCPhiBenhNhan`) giữ nguyên 100% SQL và hành vi tìm kiếm/chuyển bệnh nhân như trước (không khóa).
- **Mục đích nghiệp vụ:**
  1. **Khắc phục lỗi không tìm thấy bệnh nhân BANT khi mở Viện phí nhà thuốc từ Printer (`#74787`):** Khớp đồng thời cả `makb` và `maba` tại 4 hàm lock/select trên `FrmCPhiBenhNhan.NhaThuocBridge.cs`, ưu tiên dòng chưa thu (`dathu = 0`) khi có nhiều lượt trùng `maba`.
  2. **Tối ưu hiệu năng lọc 1 BN ăn index Zero-DDL:** Tách riêng nhánh `xbl` (`0.166 ms / 14 buf`) và nhánh `xbb` (`0.969 ms / 60 buf`, `0 Seq Scan`, bỏ lọc ngày/tháng trên nhánh định danh 1 BN giúp cứu ca BANT `bant=1` lệch ngày toa `ngayhd != kb.ngaykcb` và giao thừa `31/12 → 01/01`).
  3. **Mở rộng truy vấn `madvhd` trên `FrmInPhieuKCB`:** Khớp `(makb={1} OR maba={1}) AND mabn={2} AND COALESCE(madvhd,'') <> '' LIMIT 1`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`).
- **Bảng phiên bản tương thích (DAG 6 repo):**
  | Tầng | Module | Phiên bản cũ | Phiên bản mới |
  | :---: | :--- | :--- | :--- |
  | 1 (DAL) | `HosFees.DataAccess.dll` | `3.26.1224.1` | `3.26.1231.0` |
  | 2 (BLL) | `HosFees.BusinessLogic.dll` | `3.26.1222.0` | `3.26.1231.0` |
  | 3 (UI) | `HosFees.dll` | `3.26.1230.0` | `3.26.1231.0` |
  | 4 (EXE) | `Fees.exe` (`Fees`) | `3.26.1230.2` | `3.26.1231.0` |
  | 5 (UI) | `HosPrinter.dll` | `3.26.1230.2` | `3.26.1231.0` |
  | 6 (EXE) | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.7` | `3.26.1231.0` |
- **Tài liệu hướng dẫn (Wiki):** https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Mo-form-Vien-phi-khi-nhan-In-Nha-thuoc-YEUCAU-1167

---

### Phần 2 — Chi tiết thay đổi

- ✨: `[HosFees.DataAccess]` Thêm 3 thuộc tính `SinglePatientFilterMaBN`, `SinglePatientFilterMaKB`, `SinglePatientFilterIsBanLe` trên entity `CPhiBenhNhan`; tối ưu `GetDsBenhNhan` lọc 1 BN ăn index Zero-DDL (`0.969 ms / 60 buf` cho `xbb`, `0.166 ms / 14 buf` cho `xbl`, `0 Seq Scan`, giữ nguyên 100% SQL cũ khi `Fees.exe` độc lập).
- 🐛: `[HosFees]` Cập nhật 4 hàm `IsLockedPatientMatch`, `IsCurrentBenhNhanGridRowLockedMatch`, `PruneDsBenhNhanToLockedPatient`, `SelectTargetBenhNhanRow` khớp cả `makb` và `maba`, reset sạch 3 cờ filter tại `ExecuteNhaThuocOpenRequest` (`finally`), `ResetNhaThuocCachedState`, `ClearSinglePatientLockForCacheReset` và `loadDSBenhNhan` (`finally`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1167
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/914
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`), kiểm chứng `EXPLAIN (ANALYZE, BUFFERS)` đa DB (`PG 9.4.26` & `11.5`/`11.19`).
- 📕: E2E WinForms trên `tmp_repro_yc1167_bant_74787` (`0% PII`, `10/10` ảnh S3 `HTTP 200`):

![Đối chiếu TRƯỚC / SAU sửa BANT mở Viện phí nhà thuốc từ Printer (YEUCAU#1167 PA 2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612301958-1542_e2e-yc1167-pa2-00-compare-before-after.png)

![Case 1 (TRƯỚC sửa v.3.26.1230.2): BANT 2026005379/N2026152108 lưới rỗng 0/0 và cảnh báo Không tìm thấy](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301938-1526_e2e-yc1167-pa2-01-before-bant-not-found.png)

![Case 2A (SAU sửa — Mode 1): Tự khớp 1/1 dòng BANT BHYT + nạp đủ AC07+AC10 = 75,792 đ, dừng chờ Lưu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301945-1527_e2e-yc1167-pa2-02-after-mode1-ready.png)

![Case 2A (SAU sửa — Mode 1 đã Lưu + VietQR): Số CT NC3.00001/12 = 75,792 đ, makb=2612006870, 0 -TEMP](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301947-1531_e2e-yc1167-pa2-03-after-mode1-saved-qr.png)

![Case 2B (SAU sửa — Mode 2): 1 chạm tự mở → nạp → Lưu NC3.00002/12 → ShowQR polling 2.5s](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301949-1536_e2e-yc1167-pa2-04-after-mode2-autosave-qr.png)

![Case 3 (Warm Cache 1/3 — Bán lẻ xbl): BLNB7.00001/1226 ăn index chungtu_idx_fees + pshdxn_idx3](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301952-1538_e2e-yc1167-pa2-05a-xbl.png)

![Case 3 (Warm Cache 2/3 — BANT Thu phí): 2026005126/N2026151830 sạch state xbl, tự khớp 1/1 dòng Thu phí](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301954-1539_e2e-yc1167-pa2-05b-bant-thuphi.png)

![Case 3 (Biên — BANT bant=1 lệch ngày toa 20 ngày): 2026001220 ngayhd=01/12 != ngayvv=21/12 nạp đủ 11/11 thuốc](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301955-1540_e2e-yc1167-pa2-06-bant1-date-mismatch.png)

![Case 3 (Warm Cache 3/3 — Ngoại trú thường xbb): 2026005427/2612006960 sạch state Warm Cache, khóa đúng 1/1 BN](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301957-1541_e2e-yc1167-pa2-05c-xbb-ngoaitru.png)

![Case 3F (Hồi quy — Fees.exe độc lập): Không khóa lưới, giữ nguyên 100% SQL và tìm kiếm bình thường](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301952-1537_e2e-yc1167-pa2-07-fees-standalone-unlocked.png)

## [v.3.26.1230.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612302-NasDHSolutions.json)</sup></sup></sub>
### [TOLAPTRINH#295] Phát hành B4 `Fees.exe` đồng bộ ký số EMR 3 tầng (`XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1`)
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Rebuild phát hành **`Fees.exe`** đồng bộ trọn bộ DLL ký số EMR 3 tầng Phần 1/2 (`XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1`): bỏ hẳn `vai_tro` và fallback `"Cấp N"` (`#73504`), gỡ chặn cục bộ CTS ở client, zero-password `Action="XEM"`, tương thích `dh-chukyso-go >= fcdaf621`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`).
---
### Phần 2 — Chi tiết thay đổi
- ✨: Đồng bộ B4 `Fees.exe` liên kết `XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1` (`PR #891`, không sửa mã nguồn C# của `Fees`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/295
- 📗: Zero-DDL 100%.
- 📕: Đã kiểm chứng build Release 10/10 DAG và E2E 2 chế độ (`0% PII`, `0% QR`):
  - ![E2E EMR_KY_THEO_QUY_TRINH=true (DA_TRINH_KY)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612290809-367_capture_e2e-295-pkpn-r2_1798531725841.png)
  - ![E2E EMR_KY_THEO_QUY_TRINH=false (DA_KY_DU EasyCA sandbox)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612290813-369_capture_e2e-295-pkpn-r2_1798532011261.png)

## [v.3.26.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612301-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (YEUCAU#1168 · PR #890)

- **Mục đích:** Nâng cấp bộ sinh chuỗi VietQR VietinBank (`OTH.PAY.ViettinBank.QRCode.dll v.1.26.1230.0` tích hợp vào `Fees.exe v.3.26.1230.1` và `HospitalPrinter.exe v.3.26.1230.2`) hỗ trợ truyền động tên bệnh nhân (`{{Hoten}}` / `{{tenbn}}`, `{{Mabn}}`, `{{Makb}}`, `{{Maba}}`, `{{IdKhambenh}}` / `{{sobl}}`...) vào nội dung thanh toán trường `62.08`, tự bỏ dấu tiếng Việt chuẩn ASCII (gồm `đ`/`Đ`), tự cắt độ dài an toàn và tự tính lại độ dài TLV `62.08` / `62` + CRC-16/CCITT-FALSE.
- **Biến chạy thử an toàn (MẶC ĐỊNH TẮT — không ảnh hưởng khách hàng khác):**
  - Đặt bên trong node `VietQRVietinbank` (và/hoặc `VietQRVietinbankNhaThuoc`) của cấu hình JSON `current.coderun` (`code = 'qrcode_qrListener'`):
    - **`"EnableDynamicTag62"`** (`bool`, mặc định **`false`** khi không khai báo / `null` / không hợp lệ): khi `false`, giữ nguyên **100% byte-for-byte** hành vi cũ cho toàn bộ khách hàng.
    - **`"MaxLength6208"`** (`int` tùy chọn, mặc định **`25`**, tự clamp an toàn trong `[1, 95]`): giới hạn độ dài tối đa của nội dung trường `62.08` (bao phủ `99,8%` bệnh nhân mẫu Viện YDHDT).
  - **Chống rò key cấu hình vào QR:** Cả nhánh `false` và `true` đều chỉ xuất các thẻ EMVCo 2 chữ số `^\d{2}$`, bảo đảm `EnableDynamicTag62` / `MaxLength6208` không bao giờ lọt vào chuỗi QR.
- **Hướng dẫn bật chạy thử cho Viện YDHDT (`79426`):**
  - Trong `current.coderun` (`code = 'qrcode_qrListener'`), bổ sung vào node `VietQRVietinbank` (và `VietQRVietinbankNhaThuoc` nếu dùng nhà thuốc): `"EnableDynamicTag62": true`, `"MaxLength6208": 25`, và đổi `"62": { "08": "{{Hoten}}" }` (hoặc `"62": "0824{{Hoten}}"`).
  - **Lưu ý quan trọng khi triển khai:** Bắt buộc **cập nhật đồng bộ tệp `qrListener.js.option.json`** trên máy chủ dịch vụ `dhqr79426` tại bệnh viện để tránh bị ghi đè lại `current.coderun` khi khởi động lại dịch vụ QR; **không cài** dịch vụ `dhqr79426` trùng tại văn phòng công ty.
  - **Xác nhận thực địa trước khi mở rộng:** Nhờ quét thử mã QR bằng **VCB Digibank / VietinBank iPay** (dừng ở màn hình xác nhận, không chuyển tiền) và xác nhận với đầu mối VietinBank xem tài khoản định danh của Viện YDHDT có ràng buộc riêng với trường `62.08` hay không.
- **Yêu cầu CSDL & dịch vụ:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`, `0` thay đổi bảng/cột/index) và **`0` câu SQL mới** (đọc trực tiếp từ object `OTH.Entity.HosFees.QRPay` trên RAM).
- **Bảng phiên bản tương thích (DAG 3 repo — `YEUCAU#1168 · PR #890`):**

| Thứ tự DAG | Module / Repo | Tập tin đầu ra | Phiên bản cũ | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.PAY.ViettinBank.QRCode` | `OTH.PAY.ViettinBank.QRCode.dll` | `1.26.0813.4` | `1.26.1230.0` |
| 2 | `Fees` | `Fees.exe` | `3.26.1230.0` | `3.26.1230.1` |
| 3 | `Printer` | `HospitalPrinter.exe` | `3.26.1230.1` | `3.26.1230.2` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Fees `v.3.26.1230.1` | `PR #890` (`e783ee89cb`)] Bổ sung biến chạy thử an toàn `EnableDynamicTag62` (mặc định `false`, cô lập tại `IsDynamicTag62Enabled(JObject)`) và `MaxLength6208` (mặc định `25`, clamp `[1, 95]`) trong `OTH.PAY.ViettinBank.QRCode/GenQR.ByVietQR.cs`; parse JSON sang `JToken` trước khi replace placeholder (`{{amount}}`, `{{billNumber}}`, toàn bộ thuộc tính scalar của `QRPay` + alias `{{tenbn}}`, `{{sobl}}`), chuẩn hóa tag `62` dạng Object & String (bỏ dấu tiếng Việt gồm `đ`/`Đ`, UPPERCASE, giữ `[A-Z0-9 ./_-]`, fallback `"CHUYEN TIEN NHANH QUA QR"` không sinh `0800`, giữ nguyên byte-for-byte sub-TLV tĩnh hợp lệ, giới hạn tổng tag `62 <= 99`), lọc khóa root `^\d{2}$` chống rò key cấu hình và bỏ qua root tag `"63"` dư trước khi tính CRC-16/CCITT-FALSE trên ASCII thuần.
- 🐛: [OTH.PAY.ViettinBank.QRCode] Khắc phục lỗi lệch độ dài sub-TLV `0824` khi đổi nội dung trường `62` (vd `"0824THANH TOAN VIEN PHI"` tự sửa thành `62230819THANH TOAN VIEN PHI`), tránh vỡ JSON khi tên BN chứa `"` / `\`, tránh lỗi `ClsExtensionMethods.replaceForce` trả rỗng khi `input == pattern`, và vá các edge case từ review độc lập (Int64 overflow cho `MaxLength6208`, trùng tag `63`, JSON non-object, unpaired UTF-16 surrogate).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1168
- 📗: Zero-DDL 100%, `0` câu SQL mới, không đụng `FrmXKXuatBL.cs` / `FrmInPhieuKCB.cs` / `HosFees` / `Printer` / `dh-javascript-sources`; giữ nguyên 100% chữ ký public method `ByVietQR.genQRDataByQrListenerOption` (binary compatibility tuyệt đối).
- 📕: Kiểm thử tự động đạt **12/12 Unit Test** (đủ 9/9 case yêu cầu, `TC-01` khớp 100% byte-for-byte với DLL `main`), review độc lập chỉ-đọc `0 P0` (đã vá `2/2 P1` + `5/7 P2`), E2E WinForms thực địa trên `Fees.exe` (`FrmCPhiBenhNhan`, DB clone cô lập `tmp_repro_yc1168_vietqr_62`, `UrlStoreBillInfo=""`, VA giả lập `9999999`, `block_external`, `eInvoiceMode=block`, `allowedExternalCount=0`) & giải mã ZXing trực tiếp ảnh `PHIẾU THU` PDF (TRƯỚC: `62280824CHUYEN TIEN NHANH QUA QR` CRC `8DD0` PASS → SAU: `62230819TEST NGUYEN THI DAO` CRC `F692` PASS, `0` key rò · **3/3 ảnh S3 `HTTP 200`, `0% PII`, `0% secret`**):
  1. ![Đối chiếu Trước/Sau PHIẾU THU & QR VietQR Tag 62.08 (ZXing decode + CRC-16 PASS)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1168/202612292221-1397_yc1168_before_after_vietqr_62_compare.png)
  2. ![FrmCPhiBenhNhan lượt TRƯỚC (EnableDynamicTag62=false, maskPii + sanitizeTitleBar)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1168/202612292221-1393_yc1168_before_frmcphibenhnhan.png)
  3. ![FrmCPhiBenhNhan lượt SAU (EnableDynamicTag62=true, 62.08={{Hoten}}, maskPii + sanitizeTitleBar)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1168/202612292221-1395_yc1168_after_frmcphibenhnhan.png)

## [v.3.26.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612300-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (YEUCAU#1167 · PR #888)

- **Vị trí trên phần mềm (UI HIS):**
  - `DHG.Hospital Printer` (`HospitalPrinter.exe`) → **Hệ thống → Cấu hình tham số** (`XFrmOptionPrinter`) → tab **Dành cho nhà thuốc** → mục **Mở form Viện phí khi nhấn In tại Nhà thuốc** (có nút link Wiki mở hướng dẫn trực tiếp).
  - Áp dụng tại màn hình **Xuất bán lẻ** (`FrmXKXuatBL` — nút **In**) và **In phiếu KCB** (`FrmInPhieuKCB` — toa bác sĩ `xbb` chưa thu tiền).
  - `DHG.Hospital Fees` (`Fees.exe`) → **Thu phí ngoại trú / nhà thuốc** (`FrmCPhiBenhNhan`) và toàn bộ báo cáo thu tiền / đối soát (`FrmBangKeBL` Tab 1–4, `FrmBKThuChi`, `XFrmExchanges`).
- **Mục đích & 3 mức tùy chọn cấu hình (mặc định `0 — Tắt`):**
  - **`0` — Tắt (Mặc định):** Giữ nguyên 100% hành vi cũ của `Xuất bán lẻ` và `In phiếu KCB`.
  - **`1` — Mở form Viện phí & chỉ Lập (chưa lưu):** Khi nhấn **In** ở phiếu chưa thu, mở ngay `FrmCPhiBenhNhan` đúng bệnh nhân/phiếu (`makh = "BL" + sohd` với `xbl`, `(mabn, makb)` với `xbb`), tự lập chi phí thuốc nhà thuốc (`btnThuocNT`), để nhân viên kiểm tra và bấm **Lưu** (sau khi lưu tự `ShowQR` chuẩn `Fees`).
  - **`2` — Mở form Viện phí, tự Lập & tự Lưu luôn (+ tự `ShowQR`):** Khi nhấn **In** ở phiếu chưa thu, mở nhanh `FrmCPhiBenhNhan` (Warm Cache, không treo UI), tự lập & tự lưu phiếu thu `current.thuchi` (`nhathuoc = 1`, `loaibldv = 1`, `pay_qrid` 10 ký tự prefix `9YDHMRU`), tự `ShowQR` và tự động kiểm tra trạng thái thanh toán QR mỗi 2.5s (kể cả máy 1 màn hình qua `FrmSingleScreenQrPreview`).
- **Khóa chặt 1 bệnh nhân (`SinglePatientLock`) & Chống thu nhầm:** Khi mở `FrmCPhiBenhNhan` từ `Printer`, hệ thống khóa chặt 3 lớp (UI/ô tìm kiếm/nút Thêm/lưới BN, phím tắt `F2`/`F3`/`Ctrl+F`, tầng dữ liệu) chỉ cho xem và thao tác đúng bệnh nhân đang chọn. Khi mở `Fees.exe` độc lập, form mở tự do 100% như trước.
- **Tắt hẳn QR tạm (`-TEMP`) & Chung luồng QR chuẩn `Fees`:** Khi bật mức `1` hoặc `2`, hệ thống tắt triệt để QR tạm (`-TEMP` trên `pshdxn.pay_payid`) và ẩn/vô hiệu hóa `qrStatus` trên **cả** `FrmXKXuatBL` lẫn `FrmInPhieuKCB`. 100% giao dịch QR đi chung 1 luồng duy nhất qua `current.thuchi` và `current.exchanges` như `Fees`, đảm bảo đối soát VietinBank và HĐĐT MISA Web chính xác.
- **Cảnh báo xác nhận khi xóa phiếu thu đã nhận tiền QR (`btnXoa`):** Khi nhân viên bấm **Xóa** trên chứng từ đã nhận tiền QR (đọc tươi DB), phần mềm hiển thị hộp thoại xác nhận (`Yes/No`, nút mặc định **`Bỏ qua` / `No`**), nêu rõ số chứng từ, số tiền, mã giao dịch, rủi ro lệch sao kê VietinBank và khuyến nghị dùng chức năng **`Nhập BN trả bán lẻ`** + báo Kế toán đối soát; bấm **Bỏ qua** giữ nguyên phiếu, bấm **Đồng ý** mới đi tiếp luồng xóa chuẩn (áp dụng đồng nhất trên cả `Printer → FrmCPhiBenhNhan` và `Fees.exe` độc lập).
- **Lưu ý vận hành (`P2-1`):** Ở `FrmXKXuatBL` mức `2`, sau khi đóng `FrmCPhiBenhNhan`, lưới bán lẻ tự làm tươi trạng thái đã thu (`soctvp`, `dathu = 1`) mà chưa tự đẩy lệnh in giấy; nếu cần in phiếu giấy bán lẻ, nhân viên nhấn **In** lại (hệ thống kiểm tra đã có `soctvp`, tuyệt đối không tạo trùng phiếu thu).
- **Yêu cầu CSDL & dịch vụ:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`, không đổi bảng/cột/index) và **0 sửa `dh-javascript-sources`** (webhook `pgSQL.js` đã hỗ trợ sẵn `current.thuchi.pay_qrid`).
- **Tài liệu hướng dẫn khách hàng:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Mo-form-Vien-phi-khi-nhan-In-Nha-thuoc-YEUCAU-1167)
- **Bảng phiên bản tương thích (DAG 8 repo — `YEUCAU#1167`):**

| Thứ tự DAG | Module / Repo | Tập tin đầu ra | Phiên bản cũ | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.Entity` | `OTH.Entity.dll` | `1.26.1229.3` | `1.26.1230.0` |
| 2 | `OTH.XForms` | `OTH.XForms.dll` | `1.26.1229.4` | `1.26.1230.0` |
| 3 | `OTH.XForms.v.1.0` | `OTH.XForms.v.1.0.dll` | `1.26.1229.1` | `1.26.1230.0` |
| 4 | `HosFees` | `HosFees.dll` | `3.26.1228.1` | `3.26.1230.0` |
| 5 | `Fees` | `Fees.exe` | `3.26.1228.2` | `3.26.1230.0` |
| 6 | `HosPrinter.BangKe` | `HosPrinter.BangKe.dll` | `3.26.1226.0` | `3.26.1230.0` |
| 7 | `HosPrinter` | `HosPrinter.dll` | `3.26.1229.2` | `3.26.1230.0` |
| 8 | `Printer` | `HospitalPrinter.exe` | `3.26.1229.3` | `3.26.1230.0` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Fees | `YEUCAU#1167` · `PR #888`] Phát hành đồng bộ `Fees.exe v.3.26.1230.0` tích hợp `HosFees.dll v.3.26.1230.0` (cảnh báo xác nhận xóa phiếu thu đã nhận tiền QR bằng `XMsgBox.Ques` mặc định `Bỏ qua`, đồng nhất luồng QR chuẩn `Fees` & báo cáo thu tiền/đối soát VietinBank). Không sửa mã nguồn C# của EXE này.
- 🐛: Bảo toàn 100% hành vi `Fees.exe` độc lập (`SinglePatientLock = false`, tìm kiếm/chuyển nhiều BN bình thường) và ngăn bấm nhầm xóa phiếu thu đã nhận tiền QR.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1167
- 📗: Zero-DDL 100% (tương thích PostgreSQL `9.4+`, `0` sửa `dh-javascript-sources`). `EXPLAIN (ANALYZE, BUFFERS)`: truy vấn poll QR & kiểm tra tươi `btnXoa` dùng khóa ăn index `idx_thuchi_mabn_makb` (`0.088 ms`) & `exchanges_idx` (`0.072 ms`), `0` `Seq Scan`; Warm Cache `FrmCPhiBenhNhan` đạt `< 200 ms` (warm hit) so với cold load và `0` treo UI.
- 📕: Review độc lập chỉ-đọc 3 vòng đều đạt **PASS (`0 P0 / 0 P1`)**; E2E thực địa đầy đủ (`TC01–TC14`, `TC08-No`, `TC08-Yes`, `TC11-Confirm` + đối soát 6 báo cáo `SQL == UI`, chênh lệch `0`) trên DB clone `tmp_repro_yc1167_pa4a` (`dh-his-bridge v3.31.6`, `eInvoiceMode=block`, `blockSigning=true`, `0% PII`, `27/27` media S3 `HTTP 200`):
  - **Vòng 3 — `TC08-No` (`Printer → FrmCPhiBenhNhan`, bấm `Xóa` phiếu QR `NA4.00009/12` → hộp thoại cảnh báo xác nhận mặc định `Bỏ qua`, bấm `Bỏ qua` giữ `xoa=0`):** ![TC08-No QR Confirm](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612292202-1390_capture_agent-frmmain-06em_1798581703510.png)
  - **Vòng 3 — `TC08-Yes` (`FrmBangKeBL` Tab 4 `Phiếu thu đã xóa`, bấm `Đồng ý` xác nhận xóa phiếu QR `NA4.00009/12` `0000485` `6,500 đ` → `xoa=1`, nền hồng QR):** ![TC08-Yes Tab 4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612292206-1392_capture_agent-frmmain_expb-5hbz_1798581948730.png)
  - **Vòng 3 — `TC11-Confirm` (`Fees.exe` độc lập bấm `Xóa` phiếu QR `NA4.00002/12` `0000475` `19,500 đ` → hộp thoại cảnh báo xác nhận đồng nhất mặc định `Bỏ qua`, bấm `Bỏ qua` giữ `xoa=0`):** ![TC11-Confirm Fees](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612292204-1391_capture_agent-frmmain_expb-5hbz_1798581846610.png)
  - **Vòng 2 — `TC12` (`SinglePatientLock` khóa 1 BN trên `FrmCPhiBenhNhan` từ Printer):** ![TC12 SinglePatientLock](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1378_yc1167_tc12_single_patient_lock.png)
  - **Vòng 2 — `TC13` (Chuyển chéo Warm Cache `xbl → xbb` & khóa lại đúng BN #2):** ![TC13 Switch Lock xbb](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1379_yc1167_tc13_lock_switch_xbb.png)
  - **Vòng 2 — `TC11` (`Fees.exe` độc lập mở tự do không khóa):** ![TC11 Fees Unlocked](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1382_yc1167_tc11_fees_unlocked.png)
  - **Vòng 2 — `TC14` (Parity QR `Fees.exe` độc lập cùng luồng `9YDHMRU`):** ![TC14 Fees QR Parity](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1383_yc1167_tc14_fees_qr_parity.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 1 (Chỉ Nhà thuốc — `SQL == UI`, chênh lệch `0`):** ![FrmBangKeBL Tab 1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291451-1384_yc1167_rpt_bangkebl_tab1_nhathuoc.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 3 (`BaoCaoThuTienKCB` — `SQL == UI`, chênh lệch `0`):** ![FrmBangKeBL Tab 3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1385_yc1167_rpt_baocaothutienkcb_tab3.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 4 (`Phiếu thu đã xóa`):** ![FrmBangKeBL Tab 4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1386_yc1167_rpt_phieuthudaxoa_tab4.png)
  - **Vòng 2 — Báo cáo `FrmBKThuChi` (Chi tiết/Tổng hợp thu chi Nhà thuốc — `SQL == UI`, chênh lệch `0`):** ![FrmBKThuChi](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291451-1387_yc1167_rpt_bkthuchi_nhathuoc.png)
  - **Vòng 2 — Đối soát VietinBank `XFrmExchanges` (`thuchi.pay_payid ↔ exchanges.billid`):** ![XFrmExchanges](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1388_yc1167_rpt_vietinbank_exchanges.png)
  - **Vòng 2 — Báo cáo bán lẻ `FrmBKXuatBLe` trên `HospitalPrinter` (`SQL == UI`, chênh lệch `0`):** ![FrmBKXuatBLe](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1381_yc1167_rpt_printer_kebl.png)
  - **Vòng 1 — Giao diện tùy chọn `XFrmOptionPrinter` (3 mức `0/1/2` + link Wiki):** ![Option UI](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1362_yc1167_01_option_ui.png)
  - **Vòng 1 — `TC01` (Mode `0` Tắt giữ 100% hành vi cũ):** ![TC01 Mode 0](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1357_yc1167_tc01_mode0_old_behavior.png)
  - **Vòng 1 — `TC02A` (Mode `1` Mở & tự Lập `btnThuocNT`, chưa lưu):** ![TC02A Mode 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1359_yc1167_tc02a_mode1_lap_chua_luu.png)
  - **Vòng 1 — `TC02B` (Mode `1` Sau khi nhân viên bấm Lưu → tự `ShowQR` `9YDHMRU`):** ![TC02B Mode 1 QR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1360_yc1167_tc02b_mode1_after_save_qr.png)
  - **Vòng 1 — `TC03A` (Mode `2` Tự mở, tự Lập & tự Lưu + tự `ShowQR`):** ![TC03A Mode 2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1363_yc1167_tc03a_mode2_autosave_qr.png)
  - **Vòng 1 — `TC03B` (Webhook về → Auto-poll 2.5s tự cập nhật `Đã thanh toán thành công`):** ![TC03B Auto-poll](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1364_yc1167_tc03b_webhook_autopoll_paid.png)
  - **Vòng 1 — `TC04` (Đã thu rồi nhấn In lại không tạo trùng phiếu thu):** ![TC04 No Dup](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1361_yc1167_tc04_paid_reprint_no_dup.png)
  - **Vòng 1 — `TC03/TC05` (Bảng kê biên lai phân tách đúng Tiền mặt vs QRCODE):** ![TC03 TC05 BangKeBL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1375_yc1167_tc03_tc05_fees_bangkebl.png)
  - **Vòng 1 — `TC06` (Warm Cache đổi BN #1 → BN #2 sạch state, không rò QR):** ![TC06 Warm Cache](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1366_yc1167_tc06_bn2_warm_cache_isolation.png)
  - **Vòng 1 — `TC07` (Máy chưa có `capsoct` lần đầu → mở `FrmQuyenBL` an toàn):** ![TC07 QuyenBL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1370_yc1167_tc07_first_time_quyenbl_warn.png)
  - **Vòng 1 — `TC08` *(ảnh lịch sử bản chặn cứng Vòng 1 — đã đổi sang cảnh báo xác nhận `TC08-No`/`TC08-Yes` ở Vòng 3)*:** ![TC08 Historical](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1365_yc1167_tc08_btnxoa_qr_hard_blocked.png)
  - **Vòng 1 — `TC10` (Toa BS `xbb` trên `FrmInPhieuKCB` gộp 2 toa trước/sau):** ![TC10 xbb](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291405-1377_yc1167_tc10_xbb_before_after_composed_v2.png)
  - **Vòng 1 — `TC11` (Hồi quy `Fees.exe` độc lập Vòng 1):** ![TC11 V1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1371_yc1167_tc11_fees_standalone_regression.png)
  - **Video E2E có overlay (`TC03` / `TC06` Warm Cache Hit):** https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291404-1367_video_agent-frmmain-cnk3_1798552240114.mp4

## [v.3.26.1228.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612282-NasDHSolutions.json)</sup></sup></sub>

### v.3.26.1228.2 — Bổ sung Mã BN, Số ID, Ngày CT (dd/MM/yyyy HH:mm:ss) cho Báo cáo thu tiền KCB & Phiếu thu đã xóa, tối ưu fallback pay.exchanges (YEUCAU#1164#72275 · PR #866)

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Đóng gói phát hành **`Fees.exe v.3.26.1228.2`** tích hợp **`HosFees.dll v.3.26.1228.1`** — bổ sung đầy đủ 3 cột **Mã BN (`mabn`)**, **Số ID (`makb` — khớp cột `Số ID` trên Tab 1 `Biên lai`)**, và **Ngày CT (`ngayct`, định dạng `dd/MM/yyyy HH:mm:ss`)** lên lưới hiển thị & file Xuất Excel của cả **Tab 3 (`Báo cáo thu tiền KCB`)** và **Tab 4 (`Phiếu thu đã xóa`)** trên `FrmBangKeBL`; nâng định dạng `dd/MM/yyyy HH:mm:ss` cho popup `Xem biên lai con` (`Ngày giờ thu` / `Ngày xóa`); sửa `BuildGroupedTable` tính đúng `minNgayCt` khi gộp theo bệnh nhân trên RAM; bổ sung mô tả `mabn`/`makb`/`soct` trong `FieldList` của `Thiết kế mẫu in`; và tối ưu `EnrichMissingBankTransId` bỏ quét thừa `pay.exchanges` trên phiếu tiền mặt không có bằng chứng QR.
- **Phạm vi ảnh hưởng & mặc định an toàn:** **`Zero-DDL 100%`**. Giữ nguyên chuẩn hóa `ClassifyPaymentMethod` (`Tiền mặt` / `Chuyển khoản` / `Tiền mặt / Chuyển khoản`), giữ nguyên mẫu in mặc định 13 cột `A–M` khổ A4 ngang `1099f` (`XRptBaoCaoThuTienKCB.cs` không đổi, tránh vỡ trang), giữ nguyên Tab 1 / Tab 2 và luồng đối soát Excel VietinBank.
- **Yêu cầu CSDL / dịch vụ kèm theo:** **`Zero-DDL 100%`** — tương thích hoàn toàn **PostgreSQL `9.4+` → `17`**, không thay đổi bảng/cột/index.
- **Bảng phiên bản tương thích (2 repo DAG — `PR #866` / `ea08c545b2`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | 1 | `HosFees.dll` | `v.3.26.1228.1` |
  | 2 | `Fees.exe` | `v.3.26.1228.2` |
- **Mô tả hệ thống:** https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1164-mo-rong-bao-cao-thu-tien-kcb-doi-soat-vietinbank.md
- **Hướng dẫn sử dụng:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Vien-phi-Bao-cao-thu-tien-KCB-va-doi-soat-VietinBank-YEUCAU-1164) | [HTML offline](https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/vien-phi/bao-cao-thu-tien-kcb-va-doi-soat-vietinbank-yeucau-1164.html)

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Fees | `PR #866` (`ea08c545b2`)] Phát hành `Fees.exe v.3.26.1228.2` tích hợp `HosFees.dll v.3.26.1228.1` (không sửa mã nguồn C# của EXE): bổ sung 3 cột `Mã BN` (`mabn`, 92px), `Số ID` (`makb`, 96px) trước `Tên Người bệnh` và `Ngày CT` (`ngayct`, `dd/MM/yyyy HH:mm:ss`, 132px) cho cả Tab 3 & Tab 4 (Tab 4 đổi `"Ngày thu"` → `"Ngày CT"` và nâng `"Ngày xóa"` lên `dd/MM/yyyy HH:mm:ss`); nâng `FrmChiTietBienLaiCon` lên `dd/MM/yyyy HH:mm:ss`; mở rộng Xuất Excel lên 16 cột `A–P` (Tab 3) & 17 cột `A–Q` (Tab 4) với text `@` cho `mabn`/`makb` và dời chuẩn công thức `=SUM(H..K)` (lệch `0.00 đ` vs lưới); bổ sung mô tả `mabn`/`makb`/`soct` trong `BuildFieldListDescriptions()` (giữ nguyên mẫu in mặc định 13 cột `A–M`).
- 🐛: [HosFees] (1) Vá `BuildGroupedTable` tính đúng `minNgayCt` thực sự trong nhóm (bỏ qua `DBNull`/`DateTime.MinValue`) khi Tab 4 lọc theo `Ngày xóa` (`ORDER BY tc.ngayxoa ASC`), đồng bộ guard `nx != DateTime.MinValue` cho `maxNgayXoa`; (2) Vá lỗi P1 review độc lập trên Janus GridEX `FilterRow` cột `DateTime` (không lọc được `dd/MM/yyyy` trên `en-US` và `HH:mm` trên mọi locale) bằng cột hiển thị `ngayct_text`/`ngayxoa_text` + `DateTimeTextComparer`; (3) Tối ưu `EnrichMissingBankTransId` / `LookupBankTransIdsByTransactionIds`: giữ nguyên tra `current.exchanges` có index và chỉ fallback `pay.exchanges` cho dòng có bằng chứng QR (`thucthu_pay > 0 || !IsNullOrWhiteSpace(pay_payid) || non-cash pay_type`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1164
- 📗: Zero-DDL 100%, tương thích PG `9.4.26` (`duc_so10_script:5436`, 0 lỗi SQL `42703`/`42P01`) & PG `11.5` (`binh_vienydhdt_2026n_new:5433`). `EXPLAIN ANALYZE`: `current.exchanges` `Index Scan` (`0.055 ms`), `pay.exchanges` `Seq Scan` (`1.131 ms`). `get_sql_trace` sau tối ưu: ngày `26/12/2026` (396 phiếu: 185 QR + 211 tiền mặt) giảm về **`0` query thừa sang `pay.exchanges`** (trước: 211 mã); ngày `14/12/2026` (`sobl=0000373`, `EDHFSMEKGA`, `bankinfo=""`) giảm từ 392 mã xuống **đúng `1` mã `EDHFSMEKGA` (`9.87 ms`, 0 lỗi)**; bật `Gộp theo bệnh nhân` trên Tab 4 `Lọc theo: Ngày xóa` tốn **`0` SQL mới**.
- 📕: Build MSBuild `HosFees.dll` & `Fees.exe` (`0` lỗi), review độc lập chỉ-đọc **`0 P0 / 0 P1 / 0 P2`**, đối soát Excel `=SUM(...)` Tab 3 (`179,911,254 đ`) & Tab 4 (`13,512,494 đ`) lệch **`0.00 đ`**, E2E WinForms qua `dh-his-bridge v3.31.3` đạt đủ 6/6 ca (**10/10 ảnh S3 `0% PII`, `HTTP 200`**):
  1. ![Ca 1 — Tab 3 lọc 0002165 (trái: Mã BN 2026005371, Số ID 2612006851)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1307_yc1164_ca1_tab3_0002165_left.png)
  2. ![Ca 1 — Tab 3 lọc 0002165 (phải: Chuyển khoản, Ngày CT 26/12/2026 15:22:47)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1308_yc1164_ca1_tab3_0002165_right.png)
  3. ![Ca 2 — Tab 4 lọc 0002164 (trái: Mã BN, Số ID, nền hồng QR đã xóa)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1313_yc1164_ca2_tab4_0002164_left.png)
  4. ![Ca 2 — Tab 4 lọc 0002164 (phải: 900T26C17PHV9AMT, Ngày CT 15:16:28, Ngày xóa 15:22:08)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1315_yc1164_ca2_tab4_0002164_right_v2.png)
  5. ![Ca 2 — Tab 4 Lọc theo Ngày xóa + Gộp theo BN (0 SQL, minNgayCt 14:46:00)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1316_yc1164_ca2_tab4_gop_minngayct.png)
  6. ![Ca 3 — Popup Xem biên lai con Tab 4 (Ngày giờ thu & Ngày xóa HH:mm:ss)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1317_yc1164_ca3_bienlaicon_tab4.png)
  7. ![Ca 4 — Xem trước trang in mặc định giữ nguyên 13 cột A–M](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1311_yc1164_ca4_printpreview_13col.png)
  8. ![Ca 4 — Trình thiết kế mẫu in .repx (FieldList đủ mabn, makb, soct, ngayct, ngayxoa)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1312_yc1164_ca4_designer_fieldlist.png)
  9. ![Ca 6 — Hồi quy Tab 1 Biên lai (622 dòng, 0 lỗi)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1318_yc1164_ca6_tab1_regression.png)
  10. ![Ca 6 — Tương thích đa DB PG 9.4.26 (duc_so10_script:5436, 0 lỗi SQL)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612281356-1319_yc1164_ca6_pg94_tab3.png)

## [v.3.26.1228.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612281-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Cho phép cấu hình ánh xạ nhóm máy PACS (**Tab 3 `XFrmOptionPACS` — `Mapping Nhóm Máy (dmloaicls)`**) có hiệu lực đầy đủ khi bệnh viện dùng kết nối **`ECO_HL7`** (cả khi gửi chỉ định mới `CREATE_ORDER` lẫn hủy chỉ định `CANCEL_ORDER`, trường `OBR-24`), đồng thời giữ an toàn mặc định ECO và chặn ký tự đặc biệt HL7 làm lệch bản tin.
- **Phạm vi ảnh hưởng:** Tab 3 `XFrmOptionPACS` (`HospitalAdmin`) và luồng gửi/hủy chỉ định `ECO_HL7` (`Diagnose`, `Prescription`, `Treatment`, `Register`, `Fees`). Giữ nguyên `ORC-5=SC` khi gửi mới và `ORC-5=CA` khi hủy.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** — cấu hình lưu trong JSON `current.coderun` (`code = 'EOptionPACS'`), **0 query phát sinh mới** (dùng cache RAM TTL 60s sẵn có của `PacsOptionHelper`), tương thích hoàn toàn **PostgreSQL `9.4+`**.
- **Tương thích ngược:** Các bệnh viện `ECO_HL7` cũ **chưa có** hoặc để `ModalityGroupMap = null` vẫn giữ nguyên ánh xạ chuẩn ECO (`XQ/XQKTS → DX`, `CCT → CT`, `MRI → MR`, `SA → US`, `NS1 → ES`, `NS2 → ED`, `DT → ECG`, `DN → EEG`, `LX/CN/LHN/TL/DC → OT`, `MG → DX`); mở `XFrmOptionPACS` không còn tự bơm bộ mặc định VIETRAD (`XQ → DR`, `DT → TDCN`...).
- **Lưu ý quan trọng cho Tổ Triển Khai:** Rà soát lại **Tab 3 `Mapping Nhóm Máy (dmloaicls)`** tại các bệnh viện đang bật `ECO_HL7` mà **trước đây đã từng lưu giá trị nháp / thử nghiệm** (ví dụ `CCT → CTXXX` trên `emr_omon`) trước khi đưa vào vận hành chính thức, vì từ bản này `ECO_HL7` sẽ gửi đúng giá trị đã cấu hình trên Tab 3 vào `OBR-24`.
- **Bảng phiên bản tương thích (9 repo DAG — `PR #862` / `e2fb0abb1f`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | 1 | `OTH.Entity.dll` | `v.1.26.1228.1` |
  | 1 | `DH.PublicCLS.dll` | `v.3.26.1228.0` |
  | 2 | `OTH.XForms.v.1.0.dll` | `v.1.26.1228.2` |
  | 3 | `HospitalAdmin.exe` | `v.3.26.1228.4` |
  | 3 | `Diagnose.exe` | `v.3.26.1228.1` |
  | 3 | `Prescription.exe` | `v.3.26.1228.1` |
  | 3 | `Treatment.exe` | `v.4.26.1228.2` |
  | 3 | `Register.exe` | `v.3.26.1228.0` |
  | 3 | `Fees.exe` | `v.3.26.1228.1` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Fees | `PR #862` (`e2fb0abb1f`)] Phát hành `Fees.exe v.3.26.1228.1`: Đóng gói phát hành `Fees.exe v.3.26.1228.1` tích hợp bộ DLL `PR #862` (`OTH.Entity v.1.26.1228.1`, `DH.PublicCLS v.3.26.1228.0`, `OTH.XForms.v.1.0 v.1.26.1228.2`). Không sửa mã nguồn C# của EXE này.
- 🐛: Khắc phục lỗi `ECO_HL7` bỏ qua `ModalityGroupMap` khi gửi mới (`DO56/LX` gửi `OBR-24=OT` thay vì `SC`, `CH3079/CCT` gửi `OBR-24=CT` thay vì `CTXXX`) và gửi thô `LX`/`CCT` khi hủy; chặn lệch số cột `|` bằng `SanitizeHl7Modality()` (`| ^ ~ \ &` + `char.IsControl`); vá P1 #1 tại `XFrmOptionPACS.LoadDataFromDB()` tránh ghi đè mặc định VIETRAD vào `current.coderun` của BV `ECO_HL7` cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1165
- 📗: Zero-DDL 100% — JSON `current.coderun` (`code = 'EOptionPACS'`), 0 query DB phát sinh mới (`EXPLAIN (ANALYZE, BUFFERS)`: `0.097 ms`, `shared hit=2`).
- 📕: Unit test `Yc1165Tests` **153/153 PASS**, review độc lập chỉ-đọc **`APPROVE_WITH_NOTES` (`0 P0 / 0 P1`)**, E2E WinForms trên clone `tmp_repro_yc1165` (`dh-his-bridge v3.31.3`, mock loopback, `0% PII`, **6/6 ảnh S3 `HTTP 200`**):
  1. ![So sánh Trước / Sau (Case 1 vs Case 2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1292_debug-image-diagnose-yc1165-compare-before-after.png)
  2. ![Case 1 — Trước sửa (DO56→OT, CH3079→CT)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1288_debug-image-diagnose-yc1165-case1-before-clean.png)
  3. ![Case 2 — XFrmOptionPACS Tab 3 (ECO_HL7, caption/hint mới, SC)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1289_debug-image-admin-xfrmoptionpacs-yc1165-tab3-eco.png)
  4. ![Case 2 — XFrmOptionPACS Reset mặc định ECO_HL7](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1290_debug-image-admin-xfrmoptionpacs-yc1165-reset-eco.png)
  5. ![Case 2 — Sau sửa (DO56→SC, CH3079→CTXXX CREATE & CANCEL)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1291_debug-image-diagnose-yc1165-case2-after.png)
  6. ![Vá P1 #1 — Mở XFrmOptionPACS ECO_HL7 (ModalityGroupMap=null) giữ Mặc định ECO](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281230-1293_debug-image-admin-xfrmoptionpacs-yc1165-eco-null-map-safe.png)

## [v.3.26.1228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612280-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Hoàn thiện bản khắc phục KT1 `YEUCAU#1150` theo hướng **PA 2B (Tái dùng RAM `0` SQL trên 3 form thu phí Ngoại trú / Nội trú / BANT + Hot-Reload + Tối ưu SQL PG `9.4+`)**, xử lý triệt để phiếu BHYT tách riêng phiếu dịch vụ (`loaibldv = 1`, `thucthubh = 0`, `synchddt = 0`), đồng nhất mô hình `soctvphd` và `soctvpcl`, và chuẩn hóa nhãn cấu hình `"BHYT có chênh lệch / không thanh:"`.
- **Phạm vi ảnh hưởng & mặc định:** Cờ `V_UseDetailInvoiceBHYTChenhLech` giữ mặc định **`Khong`** (bảo toàn 100% hành vi xuất 1 dòng gộp của Nhóm 2). Khi bật **`Co`**, các phiếu BHYT có chênh lệch / không thanh tự động tách đúng chi tiết từng mặt hàng theo đơn giá hiệu dụng (`Sum == thucthu`), đổi TẮT ↔ BẬT trong `XFrmHisOption` có hiệu lực tức thì không cần đóng/mở lại form thu phí.
- **Yêu cầu CSDL / dịch vụ kèm theo:** **`Zero-DDL`** — tương thích PostgreSQL `9.4+` → `17`, `0 Seq Scan`, không đổi `OTH.Entity.dll`.
- **Phiên bản tương thích (thứ tự DAG):** `OTH.Adapter.dll` → `OTH.XForms.v.1.1.dll` → `OTH.XForms.dll` → `HosFees.dll` → `Fees.exe` (riêng `Fees.exe` không sửa mã nguồn C#, chỉ build đối chiếu tích hợp & tổng hợp nhật ký phát hành).
- **Mô tả hệ thống:** https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-dong-bo-hddt-tach-chi-tiet-hang-hoa.md
---
### Phần 2 — Chi tiết thay đổi
- ✨: Tổng hợp bản sửa KT1 `YEUCAU#1150` (PA 2B) từ 4 module phụ thuộc (`OTH.Adapter`, `OTH.XForms.v.1.1`, `OTH.XForms`, `HosFees`): tái dùng lưới RAM `DgCls`/`DgThuoc` (`0` SQL vào `current.chidinhcls`/`current.pshdxn` trên 3 form thu phí), đồng nhất logic chênh lệch cho cả CLS & Thuốc (`soctvphd` và `soctvpcl`), tối ưu SQL `BitmapOr` + CTE `makh_keys` cho đồng bộ cuối ngày `XFrmSync` & `HoaDonTong`, đổi nhãn `XFrmHisOption` thành `"BHYT có chênh lệch / không thanh:"`.
- 🐛: Khắc phục triệt để lỗi KT1 trên phiếu dịch vụ tách riêng (`V18..00028/12`, `loaibldv = 1`, `thucthubh = 0`), lỗi `SendHddt.Option` không hot-reload khi form đang mở, lỗi `InBackground` thiếu `DetailInvoices` & `IsFindDetailsByThuchi` dùng nhầm `this.Thuchi`, lỗi `WhenSaveThuchi` (`LuuThem`/`LuuChinh`) chưa nạp tươi lưới RAM trước khi phát hành, và 3 lỗi P1 từ rà soát độc lập (`soctvpcl` hậu tố `*_soct2`, dòng không thanh BHYT, đồng bộ Thuốc chênh lệch SQL).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1150
- 📗: Zero-DDL PG `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)`: `chidinhcls` (`BitmapOr` + `left/right`) `1.675 ms`, `pshdxn` (`CTE makh_keys`) `0.279 ms`, `0 Seq Scan`. SQL Trace Live E2E: `0` SELECT `chidinhcls`/`pshdxn` trên form thu phí.
- 📕: Build Release 5/5 DAG `0` lỗi, Unit Test `16/16 PASS` (gồm case `soct` chứa dấu `_`), Review độc lập đủ **8/8 ca E1–E8 PASS (`0 P0 / 0 P1`)**, Live E2E `dh-his-bridge v3.31.3` (mock loopback `127.0.0.1:18999`, `0` phát hành thật, `0% PII`, **11/11 ảnh S3 `HTTP 200`**):
  - Bảng tổng hợp 1 — Đối chiếu TẮT vs BẬT & Hot-Reload (`V18..00028/12`, `0` SQL): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280732-294_debug-image-fees-yeucau1150-kt1-compose-tat-vs-bat.png)
  - Bảng tổng hợp 2 — Ma trận E3, E4, E5, E7 & E8 (bản tinh gọn `a005dc7a6c6`): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280916-322_debug-image-fees-yeucau1150-kt1-compose-e3-e4-e5-e7-e8.png)
  - E1 Nội trú `V18..00028/12` BẬT (6 dòng `3,726,900đ`, `RefType=1`, `0` SQL): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280729-291_debug-image-fees-noitru-e1-v1800028-bat-6dong.png)
  - E2 Ngoại trú `49.00012/12` (`144,400đ`, `0` SQL): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280736-295_debug-image-fees-ngoaitru-e2-4900012-144400.png)
  - E3 BANT `49,00275/12` (5→4 dòng `1,468,500đ`, `0` SQL): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280739-296_debug-image-fees-bant-e3-4900275-4dong.png)
  - E4+E5 `XFrmSync` `49..00643/12` (4 dòng `878,600đ`, `RefType=1`, SQL `left/right`): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280905-312_debug-image-fees-e4-e5-xfrmsync-4900643-4dong-reftype1.png)
  - E4 `XFrmSync` `49.00637/12` (`144,400đ`): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280741-298_debug-image-fees-xfrmsync-e4-4900637-sql-clean.png)
  - E6 `XFrmHisOption` nhãn mới & Hot-Reload TẮT: ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280730-292_debug-image-fees-xfrmhisoption-nhan-moi.png) ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280732-293_debug-image-fees-noitru-e6-v1800028-tat-1dong.png)
  - E7 `InBackground` `VP7.00028/12` (`CA209` `950,000đ`, `0` SQL): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280912-318_debug-image-fees-e7-inbackground-vp700028-0sql.png)
  - E8 `MisaWeb` == `Misa DLL` `V18..00028/12` (6 dòng `3,726,900đ`, `RefType=1`, `0` SQL): ![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612280915-321_debug-image-fees-e8-misaweb-vs-misadll-v1800028-6dong-0sql.png)
---
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Mở rộng **Tab 3 `Báo cáo thu tiền KCB`**, bổ sung **Tab 4 `Phiếu thu đã xóa`**, xem/in HĐĐT **100% chỉ-đọc** khi click cột `Số hóa đơn`, hiển thị **`Số giao dịch QR` (`bankTransId`)**, đồng bộ QR thiếu từ **`dh01` (async không treo UI)** và **Đối soát tự động file Excel VietinBank** ngay trên `FrmBangKeBL`.
- **Phạm vi ảnh hưởng & mặc định:** Nguồn thu mặc định **`Chỉ Viện phí`** (giữ nguyên số liệu `YEUCAU#1157`, tôn trọng khóa `OptionFees.v_BaoCaoVPNhathuoc == TheoCauhinhmay`). Tách riêng Tab 4 (`xoa = 1`) với Tab 3 (`xoa = 0`). Hộp thoại đối soát mặc định **`Tự lấy từ dh01 khi mở = Tắt`** (không tự ghi DB khi mới mở form). Không ảnh hưởng Tab 1 / Tab 2.
- **Yêu cầu CSDL / dịch vụ kèm theo:** **`Zero-DDL`** (tương thích PostgreSQL `9.4+` → `17`). Nếu DB chưa có `current.coderun = 'qrcode_dh01'`, chức năng đối soát tự động bỏ qua `dh01` kèm hướng dẫn cấu hình Admin (`Bảng kê → Thanh toán không tiền mặt → Viettinbank - Báo cáo giao dịch → Kiểm tra giao dịch bị sót → Cấu hình dh01`).
- **Phiên bản tương thích:** **`Fees.exe v.3.26.1227.0`** đi kèm **`HosFees.dll v.3.26.1227.0`** (đã CI publish tại `dhlibraries` commit `2b6cacb48d4e`).
- **Mô tả hệ thống:** https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1164-mo-rong-bao-cao-thu-tien-kcb-doi-soat-vietinbank.md
- **Hướng dẫn sử dụng:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Vien-phi-Bao-cao-thu-tien-KCB-va-doi-soat-VietinBank-YEUCAU-1164) | [HTML offline](https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/vien-phi/bao-cao-thu-tien-kcb-va-doi-soat-vietinbank-yeucau-1164.html)
---
### Phần 2 — Chi tiết thay đổi
- ✨: Phát hành `Fees.exe v.3.26.1227.0` tích hợp `HosFees.dll v.3.26.1227.0` hoàn thiện 5 hạng mục `YEUCAU#1164` trên `FrmBangKeBL`: 3 bộ lọc (`Loại điều trị`, `Loại chứng từ`, `Nguồn thu`), cột `Số giao dịch QR` (`bank_trans_id`), Tab 4 `Phiếu thu đã xóa` (`Lọc theo: Ngày thu / Ngày xóa`, nền hồng cảnh báo QR xóa, `ReportKey` riêng), click `Số hóa đơn` xem HĐĐT chỉ-đọc (`XFrmPdfViewer`, lazy-init `ApiHddt`, hiện `sobl_hddt_old`), và `XFrmDoiSoatVietinBankExcel` tích hợp đồng bộ `dh01` async + đối soát Excel VietinBank (`ttu`/`pt`/`pttd`/`ttd` + `tu` tạm ứng + `pshdxn` nhà thuốc bán lẻ, 5 thẻ KPI, 5 trạng thái màu, tự dò header gộp `R22/R23`, parse chuỗi tiền dấu chấm VN, bỏ qua `R24`/`R432..R446`, xuất Excel kết quả).
- 🐛: `[HosFees]` Vá 4 lỗi thực tế & 5 P1 review độc lập: bỏ qua an toàn footer sao kê VietinBank `R432..R446`; tách `HasPaymentEvidence` loại sạch 981 phiếu tiền mặt có `pay_qrid` khỏi `Chỉ có ở HIS`; bổ sung đối soát `loai = 'tu'` & `current.pshdxn` (schema guard PG 9.4+, gộp hóa đơn chống tách dòng & loại trừ `-TEMP`/`_TEMP`); thay `LEFT JOIN LATERAL` trên `current.exchanges` bằng tra cứu lô `IN (...)` (`batchSize = 1000`, **giảm `>60s` xuống `~20 ms`** trên DB thiếu `idx_current_exchanges_transactionid`!); sửa `LoadNhanVienThu` (`KT1 #69133`), `condIsOutpatient`/`condIsInpatient` theo `tc.noitru`, guard `nhathuoc = 1` bảo toàn `I = F + G + H`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1164
- 📗: Zero-DDL 100%. `EXPLAIN ANALYZE`: `binh_vienydhdt_2026n_new:5433` `LoadData` `16.413 ms` + `exchanges` batch `3.753 ms`, `loai='tu'` `2.131 ms`, `pshdxn` `32.675 ms`; `db_vienydhdt_122026:5433` Tab 3 `10.124 ms` / Tab 4 `0.725 ms`; `duc_so10_script:5436` (PG 9.4.26) `0` lỗi SQL (`0.430 ms`).
- 📕: Đối soát thật Excel VietinBank `11–12/12/2026`: **`407` dòng / `198,857,566 đ`** = **`405` Khớp** (`198,329,524 đ`) + **`2` Xóa `xoa=1`** (`528,042 đ`), `0` Lệch / `0` Chỉ Excel / `0` Chỉ HIS. Live `dh01` async `27/12/2026`: `XFrmCheckMissingQr` `445 ms` (`168` GD); sync lần 1 **`113 ms`** (`+3` dòng `pay.exchanges` `152→155`, `+2` `current.exchanges` `153→155`), lần 2 **`94 ms`** (idempotent 100%, 0 treo UI). Đầy đủ **13/13 ảnh E2E S3 (`0% PII`, `HTTP 200`)**:
  - #1 Real Excel — Toàn bộ 407 GD (`198,857,566 đ`, `405` Khớp / `2` Xóa / `0` Lệch): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/yc1164_real_vietinbank_407_all/202612271314-capture_yc1164-binh_1798377256795.png)
  - #2 Real Excel — Lọc 2 phiếu xóa (`528,042 đ`): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1164/yc1164_real_vietinbank_deleted_2/202612271314-capture_yc1164-binh_1798376872109.png)
  - #3 Tab 3 trên `binh_vienydhdt_2026n_new` sau bỏ `LATERAL` (`447` dòng `12/12`, `<0.5s`): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/yc1164_binh_tab3_batched_exchanges/202612271315-yc1164_binh_tab3_clean.png)
  - #4 Live `dh01` — `XFrmCheckMissingQr` (`445 ms`, tải `168` GD): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1164/yc1164_dh01_check_missing_qr_ok/202612271318-capture_yc1164-dh01_1798377493886.png)
  - #5 Live `dh01` — `XFrmDoiSoatVietinBankExcel` mặc định `chkTuLayDh01=false`: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1164/yc1164_dh01_configured_default_unchecked/202612271319-capture_yc1164-dh01_1798377527076.png)
  - #6 Live `dh01` — Async sync xong (`113 ms`, bổ sung mới `3`, bỏ qua trùng `0`): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/yc1164_dh01_async_sync_3_inserted/202612271319-capture_yc1164-dh01_1798377552646.png)
  - #7 HM1 — Tab 3 với 3 bộ lọc (`Hóa đơn` / `Chỉ Viện phí`): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1164/202612271223-1181_yc1164_hm1_filters_hoadon.png)
  - #8 HM2 — Mẫu in `.repx` 13 cột `A–M` có `Số giao dịch QR`: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1164/202612271231-yc1164_hm2_print_preview_13col_clean.png)
  - #9 HM3a — Tab 4 `Phiếu thu đã xóa` (`Lọc theo: Ngày thu`): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1164/202612271224-1182_yc1164_hm3_tab4_deleted_ngaythu.png)
  - #10 HM3b — Tab 4 `Phiếu thu đã xóa` (`Lọc theo: Ngày xóa`, `sobl_hddt_old`): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1164/202612271224-1183_yc1164_hm3_tab4_deleted_ngayxoa.png)
  - #11 HM4 — Click `Số hóa đơn` mở `XFrmPdfViewer` chỉ-đọc: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612271226-1187_yc1164_hm4_pdf_viewer_0pii_v2.png)
  - #12 Hồi quy Tab 1 `Biên lai`: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1164/202612271228-1191_yc1164_reg_tab1.png)
  - #13 Đa DB PG 9.4.26 (`duc_so10_script:5436`, `0` lỗi SQL): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1164/202612271231-1194_yc1164_reg_pg94.png)

## [v.3.26.1226.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612261-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Hỗ trợ in, xem trước, ký số và theo dõi lịch sử in **Bảng kê 01/BV BANT theo đợt** trực tiếp tại `Printer` (radio riêng `rdoBantTheoDot`) và `Fees` (menu dropdown `btnKetToan ▼`), đồng bộ 1-1 với `Prescription`.
- **Phạm vi ảnh hưởng & mặc định:** Mặc định **TẮT (`0`)** trên cả 2 phân hệ - không ảnh hưởng 8 radio cũ tại `Printer` hay nút Kết toán thường tại `Fees`. Bật/tắt tại `OptionPrinter` (tab *Dành cho Khoa dược* -> *Quản lý bệnh án ngoại trú*) và `OptionFees` (tab *Cấu hình chung*).
- **Yêu cầu CSDL / dịch vụ kèm theo:** `Zero-DDL` (tương thích PG `9.4+`). *(Lưu ý mẫu in: 2 mẫu `XRptBKChiPhiKCB6556[.0]` cần bind `Footer.Solanin` / `Footer.TenTaiKhoanInPhieu01` nếu đơn vị muốn in số lần in lên giấy.)*
- **Phiên bản tương thích:** `Fees.exe v3.26.1226.1` (cùng chuỗi DLL `OTH.Entity v1.26.1226.2`, `OTH.Adapter v1.26.1226.3`, `OTH.XForms.v.1.0 v1.26.1226.3`, `OTH.XForms v1.26.1226.1`, `HosPrinter v3.26.1226.1`, `HosFees v3.26.1226.0`).
- **Hướng dẫn sử dụng:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-In-bang-ke-01BV-BANT-theo-dot-Printer-Fees-YEUCAU-1155) | [HTML offline](https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/printer/in-bang-ke-01bv-bant-theo-dot-printer-fees-yeucau-1155.html)

---

### Phần 2 — Chi tiết thay đổi

- ✨: Phát hành `Fees.exe` tích hợp DAG 6 gói (`OTH.Entity v1.26.1226.2`, `OTH.Adapter v1.26.1226.3`, `OTH.XForms.v.1.0 v1.26.1226.3`, `OTH.XForms v1.26.1226.1`, `HosFees v3.26.1226.0`, đóng gói kèm `XtraRPT.dll`, `DH.ChuKySo.dll`, `DH.SignEvolis.dll`, `DH.XML4750.dll`) hỗ trợ menu dropdown `btnKetToan ▼` In/Xem/Ký số Bảng kê 01/BV và link Wiki trên `XFrmOptionFees`.
- 🐛: Click thân nút trái `btnKetToan` giữ nguyên `showKetToan()` 100%; khóa mục 01/BV khi `banle = 1`; tránh `FileNotFoundException` DLL khi gọi ký số / bệnh nhân ký điện tử từ `Fees.exe`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1155
- 📗: Zero-DDL 100% (PG 9.4+); tái sử dụng `current.uuid_state` (`Bitmap Index Scan on pk_uuid_state`, `0.069 ms`), `current.nhatky` và check PK `current.bnnoitru` (`0.024 ms`); `GetBenhNhanBantTheoDot` SARGable (`0.665 ms`).
- 📕: Đã kiểm chứng E2E qua `dh-his-bridge` v3.31.1 (`0% PII`, `HTTP 200`), so sánh 1-1 `Fees` vs `Printer` vs `Prescription` khớp `0.0000%` pixel diff trên `153,525` điểm mẫu PDF. Đầy đủ **14/14 ảnh E2E S3 (`0% PII`, `HTTP 200`)**:
  - #1 Printer mặc định Tắt (0): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261203-1122_yc1155_01_printer_default_off.png)
  - #2 Option Printer (2): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261203-1123_yc1155_02_option_printer_mode2.png)
  - #3 Printer rdoBantTheoDot hàng 4: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261203-1124_yc1155_03_printer_rdoBantTheoDot_mode2.png)
  - #4 Fees mặc định Tắt (0): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261203-1125_yc1155_04_fees_default_off.png)
  - #5 Option Fees (1): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261203-1126_yc1155_05_option_fees_mode1.png)
  - #6 Fees btnKetToan split-button (104px): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261203-1128_yc1155_07_fees_mode1_dropdown.png)
  - #7 Printer 01/BV PDF v2 (sau vá makb_goc): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261205-1131_yc1155_06v2_printer_01bv_fixed_dates_clean.png)
  - #8 Option Printer kèm link Wiki: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261329-yc1155_01_option_printer_wiki_link.png)
  - #9 Option Fees kèm link Wiki: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261329-yc1155_02_option_fees_wiki_link.png)
  - #10 Bản tạm ravien=0 watermark đỏ: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261329-yc1155_03_printer_rv0_watermark_top.png)
  - #11 Printer rdoBantTheoDot 3 dòng BANT: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261329-yc1155_04_printer_rdoBantTheoDot_3rows.png)
  - #12 Ngoại trú thường không rò rỉ watermark: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261329-yc1155_05_outpatient_no_watermark_leak.png)
  - #13 Fees dropdown btnKetToan đang mở: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261329-yc1155_06_fees_btnKetToan_dropdown_open.png)
  - #14 Ghép song song 1-1 Fees vs Printer vs Prescription: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261329-1147_composed_horizontal_1798291739458.png)

## [v.3.26.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612250-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[HosFees]` Phản hồi KT2 (`#69574`) — Báo cáo thu tiền KCB (Tab `Báo cáo thu tiền KCB` trên `FrmBangKeBL`): Bổ sung bộ lọc **Hình thức TT** (`Tất cả` / `Tiền mặt` / `Chuyển khoản`) lọc tức thì trên RAM (`0` SQL) theo Cách A (lọc phiếu chi tiết TRƯỚC khi gộp BN để tổng Chi tiết = tổng Gộp 100%, đồng bộ popup `Xem biên lai con`).
- 🐛: `[HosFees]` Đồng bộ 100% WYSIWYG giữa dòng tìm kiếm lưới `FilterRow` Janus `GridEX` với nhãn tổng kết `lblSummaryKCB`, `Tổng tiền bằng chữ`, `In ấn` (mẫu mặc định & `.repx` tùy biến), `Thiết kế mẫu in` và `Xuất Excel` (đánh lại `stt = 1..n`, ghi rõ điều kiện lọc, tự xóa riêng `FilterRow` cột `phuong_thuc_tt` khi đổi `Hình thức TT` mà giữ nguyên filter cột khác, khóa nút khi `0` dòng).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1157
- 📗: Zero-DDL, `0` câu SQL mới khi đổi `Hình thức TT`, lọc `FilterRow` hoặc bật/tắt `Gộp theo bệnh nhân` (tương thích PG 9.4+ — đã xác minh `db_vienydhdt_122026:5433` PG 11.5 và `duc_so10_script:5436` PG 9.4.26).
- 📕: Vào `Báo cáo` -> `Biên lai` -> `Bảng kê biên lai thu` (`FrmBangKeBL`) -> tab `Báo cáo thu tiền KCB` -> chọn `Hình thức TT` / `Gộp theo bệnh nhân` / `FilterRow` rồi bấm `In ấn` / `Xuất Excel` / `Xem biên lai con`.
- Thực hiện theo mô tả [BỔ SUNG TAB BÁO CÁO THU TIỀN KHÁM CHỮA BỆNH (MẪU 1 - 12 CỘT A-L), XUẤT EXCEL & MẪU IN .REPX TRÊN FRMBANGKEBL](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1157-bao-cao-thu-tien-kcb-vien-ydhdt.md)
- Ảnh kiểm chứng E2E KT2 `#69574` (`0% PII`, đã xác thực HTTP 200):
  - Case 1A — Trước sửa (`FilterRow` 91 dòng CK vs nhãn xanh lệch 278 dòng / 177,448,355 đ): ![Case 1A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612251013-kt2_case1_before_filterrow.png)
  - Case 1B — Trước sửa (Print Preview lẫn 278 dòng Tiền mặt + Chuyển khoản): ![Case 1B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612251013-kt2_case1_before_print.png)
  - Case 2A — Sau sửa Mốc A `18/12 07:45–11:00` (`Hình thức TT: Chuyển khoản` = 91 dòng / 52,268,280 đ, `0` SQL): ![Case 2A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612251013-kt2_final_case2_ck_91.png)
  - Case 2B — Sau sửa Mốc A (`Hình thức TT: Tiền mặt` = 187 dòng / 125,180,075 đ, `0` SQL): ![Case 2B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612251013-kt2_case2_tm_187.png)
  - Case 2C — Sau sửa Print Preview (`Hình thức TT: Chuyển khoản`, chỉ 91 dòng CK): ![Case 2C](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_case2_ck_print.png)
  - Case 3A — Sau sửa Mốc B `19/12` (`Gộp theo bệnh nhân` + `Tất cả`: 204 dòng / 411 phiếu / 186,610,202 đ, 23 đợt hỗn hợp): ![Case 3A](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_case3_gop_all_204.png)
  - Case 3B — Popup `Xem biên lai con` đợt `2612003754` lúc `Tất cả` (4 phiếu: 2 TM + 2 CK): ![Case 3B](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_case3_popup_all_4.png)
  - Case 3C — Sau sửa Mốc B (`Gộp theo bệnh nhân` + `Chuyển khoản`: 108 dòng / 195 phiếu = 104,142,876 đ khớp Chi tiết 100%, `0` SQL): ![Case 3C](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_case3_gop_ck_108.png)
  - Case 3D — Popup `Xem biên lai con` đợt `2612003754` lúc `Chuyển khoản` (chỉ 2 phiếu CK = 1,579,884 đ): ![Case 3D](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612251013-kt2_case3_popup_ck_2.png)
  - Case 4A — Gõ trực tiếp `Chuyển khoản` vào `FilterRow` (nhãn `(đang lọc lưới)` & Bằng chữ khớp 91 dòng / 52,268,280 đ): ![Case 4A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612251013-kt2_case4_filterrow_sync.png)
  - Case 4B — Print Preview từ `FilterRow` (`STT 1..91`, `Lọc lưới: Phương thức thanh toán: 'Chuyển khoản'`): ![Case 4B](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_case4_filterrow_print.png)
  - Case 4C — Đổi `cboHinhThucTT = Tiền mặt` khi lọc 2 cột `FilterRow` (xóa trắng ô `phuong_thuc_tt`, giữ `sobl = 00001`): ![Case 4C](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_final_case4_clear_pttt_keep_sobl.png)
  - Case 4D — Biên 0 dòng `ZZZZ9999` (`0 dòng | 0 đ | Không đồng`, khóa nút tác vụ, 0 crash): ![Case 4D](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_final_case4_zero_rows.png)
  - Case 4E — Hồi quy Tab 1 `Biên lai` (`pnl_Up`/`pnl_Down` bình thường): ![Case 4E](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_case4_tab1_regression.png)
  - Case 4F — Hồi quy Tab 2 `Miễn giảm, thất thu theo biên lai` (`pnl_Up`/`pnl_Down` bình thường): ![Case 4F](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612251013-kt2_case4_tab2_regression.png)
  - Case 4G — Đa DB PG 9.4 (`duc_so10_script:5436`, mở Tab 3, đổi `cboHinhThucTT`, bấm `Xem`, 0 lỗi SQL): ![Case 4G](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612251013-kt2_final_case4_pg94.png)

## [v.3.26.1224.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612245-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612245-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612245-NasDHSolutions.json)</sup></sup></sub>
- 🐛: `[HosFees]` Xử lý phản hồi KT1 `#69133` trên tab **Báo cáo thu tiền KCB** (`FrmBangKeBL`): lọc bộ chọn **Nhân viên thu** chỉ hiển thị các nhân viên có phát sinh phiếu thu KCB (`current.thuchi`, `xoa = 0`, guard `nhathuoc = 0`, `loai IN ('pt','ttu','pttd','ttd')`) theo khoảng `Từ ngày giờ → Đến ngày giờ` giống tab `Biên lai`, kèm lazy reload + cache `(tu, den)` và bảo toàn giao tập đã chọn.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1157
- 📗: Zero-DDL (chỉ-đọc, `Index Scan thuchi_idx_fees2`, tương thích đa DB PG 9.4+).
- 📕: Vào `Báo cáo` -> `Biên lai` -> `Bảng kê biên lai thu` (`FrmBangKeBL`) -> tab `Báo cáo thu tiền KCB` -> `Nhân viên thu`.
- Thực hiện theo mô tả [BỔ SUNG TAB BÁO CÁO THU TIỀN KHÁM CHỮA BỆNH (MẪU 1 - 12 CỘT A-L), XUẤT EXCEL & MẪU IN .REPX TRÊN FRMBANGKEBL](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1157-bao-cao-thu-tien-kcb-vien-ydhdt.md)
- Ảnh kiểm chứng E2E KT1 (`0% PII`, đã xác thực HTTP 200):
  - Case 1A — Tab 1 `Biên lai` đối chiếu (`cboNhanVien` = 2 mục: `---Tất cả---` + `admin`): ![Case 1A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241544-921_capture_yc1157-kt1-before_1798126678939.png)
  - Case 1B — Tab 3 TRƯỚC sửa (nạp cả 439 NV từ `dmnhanvien`): ![Case 1B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241544-923_capture_yc1157-kt1-before_1798126773654.png)
  - Case 2A — Tab 3 SAU sửa `18/12 07:45–11:00` (chỉ còn đúng **1 NV** `Quản trị hệ thống`, giống Tab 1): ![Case 2A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241544-924_capture_yc1157-kt1-after_1798126831922.png)
  - Case 2B — Tab 3 SAU sửa `Xem` khi chọn `Quản trị hệ thống` (khớp `278` phiếu / `I = 177,448,355 đ`): ![Case 2B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241544-926_capture_yc1157-kt1-after_1798126931481.png)
  - Case 3A — Biên ngày `01/12/2026` rỗng (dropdown xóa chọn cũ an toàn, 0 crash/rác): ![Case 3A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241544-927_capture_yc1157-kt1-after_1798127010154.png)
  - Case 3B — Hồi quy Tab 1 / Tab 2 sau sửa (0% hồi quy): ![Case 3B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241544-928_capture_yc1157-kt1-after_1798127039645.png)
  - Case 3C — Đa DB PG 9.4 (`duc_so10_script:5436`, mở dropdown `0` lỗi SQL): ![Case 3C](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241544-925_capture_yc1157-kt1-pg94_1798126871690.png)

## [v.3.26.1224.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612244-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612244-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612244-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[HosFees]` Bổ sung tab **Báo cáo thu tiền KCB** trên `FrmBangKeBL` theo Mẫu 1 (12 cột A–L), lọc đến giờ:phút, chuyển chế độ Chi tiết ↔ Gộp theo bệnh nhân trên RAM (0 SQL) kèm popup Xem biên lai con, xuất Excel `.xlsx` chuẩn mẫu (không phụ thuộc Office), thiết kế mẫu in `.repx` qua `XtraRPT`, và trừ phần chênh lệch dịch vụ BHYT tách phiếu (`current.chidinhcls`, `soctvphd <> soctvp`) chống nhân đôi Quỹ BH thanh toán.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1157
- 📗: Zero-DDL (chỉ-đọc, tương thích đa DB PG 9.4+).
- 📕: Vào `Báo cáo` -> `Biên lai` -> `Bảng kê biên lai thu` (`FrmBangKeBL`) -> chọn tab `Báo cáo thu tiền KCB`.
- Thực hiện theo mô tả [BỔ SUNG TAB BÁO CÁO THU TIỀN KHÁM CHỮA BỆNH (MẪU 1 - 12 CỘT A-L), XUẤT EXCEL & MẪU IN .REPX TRÊN FRMBANGKEBL](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1157-bao-cao-thu-tien-kcb-vien-ydhdt.md)
- Ảnh kiểm chứng E2E (`0% PII`, đã xác thực HTTP 200):
  - Case 1A — Tab cũ `Biên lai` không hồi quy: ![Case 1A](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612240931-864_yc1157_case1_tab1_regression.png)
  - Case 1B — Tab mới `Báo cáo thu tiền KCB` trạng thái mặc định: ![Case 1B](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612240931-865_yc1157_case1_tab3_default.png)
  - Case 2A — `18/12/2026 07:45–11:00` Chi tiết 278 phiếu (sau vá P0 `I = 177,448,355 đ`): ![Case 2A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-893_capture_yc1157-r2-ydhdt_1798110344752.png)
  - Case 2B — `18/12/2026 07:45–11:00` Gộp 204 BN trên RAM (`0 SQL`, cột PTTT không cắt chữ): ![Case 2B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-894_capture_yc1157-r2-ydhdt_1798110371604.png)
  - Case 2C — Popup `Xem biên lai con` (`V35.00646/12 + V35.00647/12`, `F = 126,750`, `E = 253,500`, `I = 735,300`): ![Case 2C](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-899_capture_yc1157-r2-ydhdt_1798110537787.png)
  - Case 2D — `XtraReport` Print Preview trang 1 (sau vá P0): ![Case 2D](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-889_capture_yc1157-r2-ydhdt_1798110118543.png)
  - Case 2E — `XtraReport` Print Preview trang cuối (Tổng `F/G/H/I`, bằng chữ, chữ ký): ![Case 2E](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-896_capture_yc1157-r2-ydhdt_1798110404983.png)
  - Case 2F — `XtraReport` Designer `.repx` (tiêu đề `Đồng chi trả BHYT` hiển thị trọn chữ): ![Case 2F](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-903_capture_yc1157-r2-ydhdt_1798110779516.png)
  - Case 3B — `22/12/2026` hiển thị cột `Số hóa đơn` (`sobl_hddt = 00002851`): ![Case 3B](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1157/202612240931-877_yc1157_case3b_hddt_2212.png)
  - Case 3C — `19/12/2026` Gộp PTTT hỗn hợp (`Tiền mặt / Chuyển khoản` không cắt chữ, `I = 186,610,202 đ`): ![Case 3C](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-900_capture_yc1157-r2-ydhdt_1798110579367.png)
  - Case 3D — `12/12/2026` loại biên lai tổng `BLT26.0003/12`, giữ phiếu con `V25.00124/12` (`I = 142,927,773 đ`): ![Case 3D](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-902_capture_yc1157-r2-ydhdt_1798110605152.png)
  - Case 3E — Đa DB PostgreSQL 9.4 (`duc_so10_script:5436`, 0 lỗi SQL `42703`/`42P01`): ![Case 3E](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1157/202612241113-886_capture_yc1157-r2-pg94_1798109844117.png)

## [v.3.26.1224.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612243-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612243-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612243-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[HosFees.DataAccess / OTH.Adapter / OTH.Entity]` Tổng hợp triển khai PA 1A-V2 cho `Fees.exe`: đồng bộ `current.chungtu.cccdbl` & `ngaysinhbl` từ chứng từ Xuất bán lẻ (`xbl`) sang `FrmCPhiBenhNhan` (`Thu phí nhà thuốc`), tự động điền `txtCCCD_PT` cho CCCD 12 số hợp lệ qua `SetCCCDTuDong()` và lưu vào `current.thuchi.cccd` (không tự điền với CMND 9 số).
- 🐛: Đảm bảo Zero `42703` trên DB chưa chạy SQL Admin `UpdateStruc` và 0 trùng lặp doanh thu giữa các phiếu bán lẻ `BL...` độc lập.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1154
- 📗: Script SQL Admin `UpdateStruc` [ScriptSQL_YEUCAU_1154_ChungTuCccdBL.sql](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/ScriptSQL_YEUCAU_1154_ChungTuCccdBL.sql) (`current.chungtu.cccdbl varchar(20)`, PG 9.4+, Zero runtime DDL).
- 📕: Thực hiện theo mô tả [Bổ sung Số CCCD trên Xuất bán lẻ nhà thuốc & Tìm toa cũ thông minh (F5) — PA 1A-V2](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-yeucau-1154-xuat-ban-le-cccd-va-tim-toa-cu.md).
![Case 1 Trước sửa FrmXKXuatBL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240401-550_yc1154_case1_before_xbl.png)
![Case 5a Printer Zero 42703 trước SQL Admin](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240402-551_yc1154_case5_nomig_printer_zero42703.png)
![Case 5b Fees Zero 42703 trước SQL Admin](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240403-552_yc1154_case5_nomig_fees_zero42703.png)
![Case 2a Quét QR CCCD và Lưu trên FrmXKXuatBL](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240404-553_yc1154_case2_printer_qr_cccd_save.png)
![Case 2b Fees Thu phí nhà thuốc tự điền CCCD](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240416-562_capture_yc1154_fees_1798085640424.png)
![Case 2c XFrmVPNhaThuoc tự điền CCCD](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240419-563_capture_yc1154_printer_v2_1798085950907.png)
![Case 3a Smart Omnibox F5 tra CCCD 12 số](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240416-yc1154_case3_omnibox_cccd_clean.png)
![Case 3b Điều chỉnh ngày uống trên RAM](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240406-555_yc1154_case3_dieuchinh_ngayuong.png)
![Case 4a Kho 14 sang 13 gợi ý vàng trước Đổi thuốc](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240406-556_yc1154_case4_kho14_goiy_before.png)
![Case 4b Sau khi bấm Đổi thuốc HA02 sang SO08](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240407-557_yc1154_case4_kho14_goiy_after.png)
![Case 4c Toa Đông Y 06 7 thang](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240407-558_yc1154_case4_dongy06_thang.png)
![Case 5c Cảnh báo mềm CMND 9 số](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240408-559_yc1154_case5_cmnd9_soft_warn.png)

## [v.3.26.1224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612242-NasDHSolutions.json)</sup></sup></sub>
- ✨: Triển khai tự động lấy đầy đủ thông tin xuất hóa đơn (Tên Cty, Địa chỉ Cty, MST) khi nhấn thêm phiếu thu tại `Fees` (`FrmCPhiBenhNhan`, `FrmChiDinhTuDo`, `FrmCanLamSang`) và `Printer` (`XFrmVPNhaThuoc`), kèm tùy chọn bật/tắt trên `XFrmOptionFees` (mặc định TẮT) và `DevExpress FlyoutPanel` cảnh báo Tiếp nhận / trường còn thiếu.
- 🐛: Vá nút `Mst,ĐV,NCT` (`GetInfoRowBenhnhan` bỏ `catch { }` và bổ sung `mstnoict` vào `FrmCPhiBenhNhan.resx` + 4 adapter `HosFees.DataAccess`), vá bug validate `QHNS` trên `XFrmVPNhaThuoc.cs`, chặn copy nhầm địa chỉ bán lẻ và bảo toàn `diachi <= 250` ký tự.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/243
- 📗: Zero-DDL; cột `dmbenhnhan.mstnoict` đã có sẵn; option lưu `current.coderun` (`optionOnModuleFees`); truy vấn `current.thuchi` tham số hóa `ORDER BY ngayct DESC LIMIT 1`.
- 📕: Thực hiện theo mô tả [Tự động lấy thông tin xuất hóa đơn khi lập phiếu thu (Fees & Printer)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-tolaptrinh-243-auto-load-thong-tin-xuat-hoa-don.md).
![Case 1 Option Tắt](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230428-260_case1-option-off.png)
![Case 1 Tắt option + Mst,ĐV,NCT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230430-263_case1-fees-off-va-nut-mst.png)
![Case 3 Option Bật](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230430-264_case3-option-on.png)
![Case 2 Ưu tiên thuchi cũ](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230444-case2-fees-uu-tien-thuchi.png)
![Case 3 Flyout Tiếp nhận](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230433-266_case3-fees-them-flyout-v2.png)
![Case 3 CLS tự do Flyout](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230433-267_case3-fees-clstudo-flyout.png)
![Case 4 Flyout báo thiếu](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230435-268_case4-fees-thieu-3-truong.png)
![Case 4 Printer xbb Flyout](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230442-271_case4-printer-xbb-flyout.png)
![Case 5 Printer Validate QHNS](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230442-272_case5-printer-qhns-validate.png)

## [v.3.26.1224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612241-NasDHSolutions.json)</sup></sup></sub>
- ✨: Triển khai tự động lấy đầy đủ thông tin xuất hóa đơn (Tên Cty, Địa chỉ Cty, MST) khi nhấn thêm phiếu thu tại `Fees` (`FrmCPhiBenhNhan`, `FrmChiDinhTuDo`, `FrmCanLamSang`) và `Printer` (`XFrmVPNhaThuoc`), kèm tùy chọn bật/tắt trên `XFrmOptionFees` (mặc định TẮT) và `DevExpress FlyoutPanel` cảnh báo Tiếp nhận / trường còn thiếu.
- 🐛: Vá nút `Mst,ĐV,NCT` (`GetInfoRowBenhnhan` bỏ `catch { }` và bổ sung `mstnoict` vào `FrmCPhiBenhNhan.resx` + 4 adapter `HosFees.DataAccess`), vá bug validate `QHNS` trên `XFrmVPNhaThuoc.cs`, chặn copy nhầm địa chỉ bán lẻ và bảo toàn `diachi <= 250` ký tự.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/243
- 📗: Zero-DDL; cột `dmbenhnhan.mstnoict` đã có sẵn; option lưu `current.coderun` (`optionOnModuleFees`); truy vấn `current.thuchi` tham số hóa `ORDER BY ngayct DESC LIMIT 1`.
- 📕: Thực hiện theo mô tả [Tự động lấy thông tin xuất hóa đơn khi lập phiếu thu (Fees & Printer)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-tolaptrinh-243-auto-load-thong-tin-xuat-hoa-don.md).
![Case 1 Option Tắt](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230428-260_case1-option-off.png)
![Case 1 Tắt option + Mst,ĐV,NCT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230430-263_case1-fees-off-va-nut-mst.png)
![Case 3 Option Bật](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230430-264_case3-option-on.png)
![Case 2 Ưu tiên thuchi cũ](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230444-case2-fees-uu-tien-thuchi.png)
![Case 3 Flyout Tiếp nhận](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230433-266_case3-fees-them-flyout-v2.png)
![Case 3 CLS tự do Flyout](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230433-267_case3-fees-clstudo-flyout.png)
![Case 4 Flyout báo thiếu](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230435-268_case4-fees-thieu-3-truong.png)
![Case 4 Printer xbb Flyout](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230442-271_case4-printer-xbb-flyout.png)
![Case 5 Printer Validate QHNS](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230442-272_case5-printer-qhns-validate.png)

## [v.3.26.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612240-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đồng bộ phát hành OTH.Adapter.v.1.26.1224.2 (R3 P1-1 & P1-2 — AGiamDinh.4750.XML01.MA_DOITUONG_KCB.cs): thay CmdPgSQL.DbOid (live SQL pg_database) bằng KqClsToaThuocHelper.BuildDbScopeKey(CmdPgSQL.conn) (0 SQL round-trip, null-safe); bổ sung TTL 60s, giới hạn 256 entries và không cache giá trị rỗng "" cho _dmDoiTuongBhytFallbackCache; khóa chặt Guard Nhóm 0 (string.IsNullOrEmpty(bhyt) || bhyt == "0" trả "9" kể cả khi isTheTam == true).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát Unit (0 SQL pg_database, biên isTheTam) & E2E trên 192.168.50.79:5433 / db_vienydhdt_122026 thấy trực tiếp cột MA_DOITUONG_KCB (0% PII):
  - ![R3 XML01 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612240137-545_debug-image-r3-xml01-vienydhdt-case2-3-4-5c-1143.png)
  - ![R3 XML01 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612240138-543_capture_qa-adm-r3_1798076196552.png)
- ✨: Đồng bộ hóa đơn điện tử tách chi tiết hàng hóa: gom dòng CLS/Thuốc trùng mã theo đơn giá hiệu lực ở Đồng bộ cuối ngày & Hóa đơn thay thế; hỗ trợ chi tiết BHYT có chênh lệch dịch vụ (`V_UseDetailInvoiceBHYTChenhLech`).
- 🐛: Khắc phục gom nhầm nhiều dòng trùng mã ở Đồng bộ cuối ngày, thiếu `return` ở `SendHddt.cs`, thiếu `PrepareDetailInvoice` ở `Vnpt/XFrmSync.cs` và lỗi tổng kiểm tra ở các converter HĐĐT.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1150
- 📗: Zero-DDL; sử dụng `current.coderun` (`hddt_allhisoption`).
- 📕: Thực hiện theo mô tả [Đồng bộ HĐĐT tách chi tiết hàng hóa](../../Mo-ta-he-thong/FEES/Mo-ta-dong-bo-hddt-tach-chi-tiet-hang-hoa.md).
![E2E Summary](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230643-278_debug-image-fees-yeucau1150-e2e-summary.png)
![Case 1 XFrmHisOption TẮT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230420-259_debug-image-fees-xfrmhisoption-bhytchenhlech.png)
![Case 1 XFrmSync TẮT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230641-273_debug-image-fees-xfrmsync-case1-bhytchenhlech-tat.png)
![Case 1 Chi tiết TẮT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230641-274_debug-image-fees-xfrmsync-case1-chitiet-tat.png)
![Case 2 XFrmHisOption BẬT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230642-275_debug-image-fees-xfrmhisoption-case2-bat.png)
![Case 2 XFrmSync 49,00275/12](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230642-276_debug-image-fees-xfrmsync-case2-4900275-chitiet.png)
![Case 2 Hóa đơn thay thế 49..00626/12](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230643-277_debug-image-fees-xfrmsync-case2-thaythe-4900626.png)

## [v.3.26.1223.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ hóa đơn điện tử tách chi tiết hàng hóa: gom dòng CLS/Thuốc trùng mã theo đơn giá hiệu lực ở Đồng bộ cuối ngày & Hóa đơn thay thế; hỗ trợ chi tiết BHYT có chênh lệch dịch vụ (`V_UseDetailInvoiceBHYTChenhLech`).
- 🐛: Khắc phục gom nhầm nhiều dòng trùng mã ở Đồng bộ cuối ngày, thiếu `return` ở `SendHddt.cs`, thiếu `PrepareDetailInvoice` ở `Vnpt/XFrmSync.cs` và lỗi tổng kiểm tra ở các converter HĐĐT.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1150
- 📗: Zero-DDL; sử dụng `current.coderun` (`hddt_allhisoption`).
- 📕: Thực hiện theo mô tả [Đồng bộ HĐĐT tách chi tiết hàng hóa](../../Mo-ta-he-thong/FEES/Mo-ta-dong-bo-hddt-tach-chi-tiet-hang-hoa.md).
![E2E Summary](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230643-278_debug-image-fees-yeucau1150-e2e-summary.png)
![Case 1 XFrmHisOption TẮT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230420-259_debug-image-fees-xfrmhisoption-bhytchenhlech.png)
![Case 1 XFrmSync TẮT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230641-273_debug-image-fees-xfrmsync-case1-bhytchenhlech-tat.png)
![Case 1 Chi tiết TẮT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230641-274_debug-image-fees-xfrmsync-case1-chitiet-tat.png)
![Case 2 XFrmHisOption BẬT](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230642-275_debug-image-fees-xfrmhisoption-case2-bat.png)
![Case 2 XFrmSync 49,00275/12](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230642-276_debug-image-fees-xfrmsync-case2-4900275-chitiet.png)
![Case 2 Hóa đơn thay thế 49..00626/12](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1150/202612230643-277_debug-image-fees-xfrmsync-case2-thaythe-4900626.png)

## [v.3.26.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` (`v.1.26.1223.0`): chuẩn hóa thứ tự xác định `MA_DOITUONG_KCB` theo QĐ 3276/QĐ-BYT (`XML4750_MA_DOITUONG_KCB_QD3276()`), bổ sung Guard không BHYT, tối ưu cache `Common.HisObj.Dmdoituong` & static cache `current.system` (TTL 60s), và xử lý các edge case theo chỉ đạo #67483.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên `db_vienydhdt_122026` (cấp 3) & `an_omon_full_07122026` (cấp 2) (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)
  - ![XML01 Grid Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-502_composed_grid_1797989102837.png)
  - ![XML01 Grid Case 5a, 5b & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-503_composed_grid_1797989104418.png)

## [v.3.26.1222.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612221-NasDHSolutions.json)</sup></sup></sub>
---
### [2026-12-22] Yêu cầu - Fees: Cảnh báo / Chặn lập phiếu thu chi phí thuốc của toa chưa Xác nhận toa thuốc
- ✨ **Mô tả:** Phát hành Fees.exe đồng bộ với HosFees.dll (3.26.1222.1).
- ☑ **Issue Gitea:** https://i.dh-his.com/hdhiswork/YEUCAU/issues/1144

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đồng bộ logic xác định MA_DOITUONG_KCB theo QĐ 3276/QĐ-BYT từ OTH.Adapter (XML4750_MA_DOITUONG_KCB_QD3276): thêm Guard không BHYT (trừ thẻ tạm 	hetam = 1), đưa 10 và nhóm không phải tự đến (1.2 -> 1.1 -> 1.3 -> 1.4 -> 1.5 -> 1.7) lên trước nhóm tự đến (1.16/1.17 -> 1.13/1.14/1.18 -> 1.11 -> 1.12 -> 1.15 -> 3.6 -> 3.2 -> 3.3), dùng IsNoiTruThuc() cho 1.15/3.6/3.2, và cache in-memory 5 tham số current.system.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên 192.168.50.79:5433 / db_vienydhdt_122026 & 192.168.50.79:5438 / an_omon_full_07122026 (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)

## [v.3.26.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Fees thu bù theo NĐ 188 khi tổng chi phí BHYT cả đợt đạt hoặc vượt 15% lương cơ sở. Ví dụ 25.300 + 227.038 = 252.338đ, gồm 5.060đ thu bù.
- 🐛: Khắc phục thu thiếu khi tách phiếu. Ẩn nhãn đỏ và link `Chi tiết` khi không phát sinh thu bù. Dùng XMsg để chặn lưu chỉnh phiếu có chênh lệch âm.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1135
- 📗: Zero-DDL. [Mô tả thu bù NĐ 188](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-thu-bu-ND188.md)
- 📕: XML1/2/3 khớp 252.338,40đ trước làm tròn. QA cần kiểm thêm PDF 01/KBCB do dh-his-bridge#177.
![Trước sửa • Thu gộp](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201218-687_debug-image-fees-frmcpbnhan-truoc-gop.png)
![Trước sửa • Phiếu đầu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201218-688_debug-image-fees-frmcpbnhan-truoc-lan1.png)
![Trước sửa • Phiếu sau thiếu 5.060đ](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201218-689_debug-image-fees-frmcpbnhan-truoc-lan2.png)
![Trước sửa • Dịch vụ](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201218-690_debug-image-fees-frmcpbnhan-truoc-dichvu.png)
![Trước sửa • V26](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1135/202612201218-691_debug-image-fees-frmcpbnhan-truoc-v26.png)
![Sau sửa • Dịch vụ](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201233-699_debug-image-fees-frmcpbnhan-final-dichvu.png)
![Sau sửa • Thu gộp](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201233-700_debug-image-fees-frmcpbnhan-final-gop.png)
![Sau sửa • Phiếu đầu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201233-701_debug-image-fees-frmcpbnhan-final-lan1.png)
![Sau sửa • Phiếu sau gồm thu bù](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201233-702_debug-image-fees-frmcpbnhan-final-lan2.png)
![Chi tiết các phiếu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1135/202612201233-705_debug-image-fees-frmcpbnhan-final-v26.png)
![Chặn lưu chỉnh âm](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1135/202612201233-703_debug-image-fees-frmcpbnhan-final-chitiet.png)
![Sau sửa • V26](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1135/202612201233-704_debug-image-fees-frmcpbnhan-final-chinh.png)
![XML1 • Tổng hợp](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201625-707_debug-image-admin-xml-xml1-178.png)
![XML2 • Thuốc](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201625-708_debug-image-admin-xml-xml2-178.png)
![XML3 • Dịch vụ](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1135/202612201625-709_debug-image-admin-xml-xml3-178.png)

## [v.3.26.1217.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612173-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612173-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612173-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosFees.DataAccess, HosFees.BusinessLogic] Tính mức cùng chi trả theo tổng BHYT toàn đợt khám khi thu thêm.
- 🐛: [HosFees.DataAccess, HosFees.BusinessLogic] Thu phí ngoại trú BN trái tuyến tính sai 50% dù toàn đợt đã vượt 15% lương cơ sở.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1138
- 📗: Không thay đổi DDL/DML, không thêm câu truy vấn.
- 📕: Fees -> Thu phí ngoại trú -> Thêm. Thực hiện theo mô tả [SỬA LỖI THU TIỀN NGOẠI TRÚ BỆNH NHÂN TRÁI TUYẾN KHI TỔNG BHYT TOÀN ĐỢT VƯỢT 15% LƯƠNG CƠ SỞ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-loi-1138-thu-ngoai-tru-trai-tuyen-vuot-muc-cung-chi-tra.md)
![Case 1-2: Trước (50% - 14.876) vs Sau (52.5% - 15.620)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612170425-238_debug-image-fees-frmcphibenhnhan-loi1138-case1-truoc-sau.png)
![Case 2: Đã lưu phiếu thu 52.5% - 15.620](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612170425-237_debug-image-fees-frmcphibenhnhan-loi1138-case2-daluu.png)
![E2E nút Chỉnh BN trái tuyến: KT5.00001/12 giữ đúng 52.5% - 15.620](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612171006-debug-image-fees-frmcphibenhnhan-loi1138-chinh-traituyen-clean.png)
![Case 3: Chưa vượt ngưỡng giữ 50%](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612170425-239_debug-image-fees-frmcphibenhnhan-loi1138-case3-truoc-sau.png)
![Case 4 & 4d: hdthudichvu = 3](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612170425-240_debug-image-fees-frmcphibenhnhan-loi1138-case4-truoc-sau.png)
![Case 4a đúng tuyến đã thu CLS đợt 1](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612170710-254_debug-image-fees-frmcphibenhnhan-loi1138-case4a-dungtuyen-truoc-sau.png)
![Case 4a loại vận chuyển](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612170425-249_debug-image-fees-frmcphibenhnhan-loi1138-case4a-vc-truoc-sau.png)
![Case 4c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612170425-242_debug-image-fees-frmcphibenhnhan-loi1138-case4c-truoc-sau.png)
![Case 4c bổ sung: BN đúng tuyến quyền lợi 100% (ptthu = 0, BHYT 706.558đ >= 379.500đ) giữ đúng BN trả 0%](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1138/202612171008-265_debug-image-fees-frmcphibenhnhan-loi1138-case4c-dungtuyen-ptthu0.png)

## [v.3.26.1217.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612172-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612172-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612172-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp nâng cấp phát hành HĐĐT MISA (`PA 1`): bổ sung tùy chọn `V_MisaSendBuyerCodeByPrefixFKey` (mặc định TẮT `NotUse = 0`) trong `XFrmHisOption` để truyền thêm `current.thuchi.hddtprefixfkey` vào trường `BuyerCode` cho cả kênh MISA Web (`SignType = 2`) và MISA DLL/Portal (`.p12`/HSM), áp dụng cho Viện phí, Nhà thuốc và Hóa đơn tổng (`blt`).
- 🐛: Kiểm chứng E2E 5/5 kịch bản an toàn (`allowedExternalCount = 0`) xác nhận tương thích ngược khi tắt tùy chọn (`BuyerCode` không xuất hiện trong JSON), bảo toàn `BuyerCode` gốc khi phát hành thay thế (`synchddt != 0`) và không truyền nhầm mã fallback `soct.random`. (Đồng thời build kiểm chứng 0 lỗi trên `Printer` / `HospitalPrinter.exe` `XFrmVPNhaThuoc` và `HospitalAdmin.exe`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1131
- 📗: Zero-DDL — cấu hình lưu JSON tại `current.coderun` (`code = 'hddt_allhisoption'`). Xem đặc tả DH-02 đầy đủ: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-misa-buyercode-1131.md
- 📕: Ảnh E2E (`XFrmHisOption`, VP DLL, NT MisaWeb, `HospitalPrinter.exe`, `BLT` & Hồi quy): https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1131/202612170619-605_debug-image-fees-xfrmhisoption-tat-bat-buyercode.png | https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1131/202612170619-613_debug-image-fees-vp-dll-before-after-case1-case2.png | https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1131/202612170619-610_debug-image-fees-nt-misaweb-case3-case4-regression.png | https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1131/202612170619-604_debug-image-printer-xfrmvpnhathuoc-case3b-misaweb.png | https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1131/202612170619-614_debug-image-fees-case4-vp-and-case5b-blt.png

## [v.3.26.1217.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612171-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees / OTH.Common, OTH.Entity, OTH.Adapter, OTH.XForms, OTH.XForms.v.1.1, HosFees.DataAccess, HosFees] Triển khai giải pháp tổng thể 4 trụ cột (`PA-Full`) kiểm soát CCCD tại phân hệ Thu phí & lập HĐĐT: (1) lọc loại giấy tờ `IsEligibleForHddtCccd` cho `SetCCCDTuDong`, nút `...`, `XFrmHoaDonTong`; (2) 4 cấu hình khóa chặn linh hoạt trong `XFrmHisOption` kèm miễn trừ Tạm ứng/MST-QHNS/Hộ chiếu; (3) kiểm tra CCCD 2 tầng (`CccdValidator` + `HddtCccdGuard`) & defense-in-depth trên `CreateInv`/`CreateInvAndDownloadInv`; (4) hộp thoại cập nhật nhanh `XFrmCapNhatCccdHddt` (không cần mở khóa `dain = 1`) và bảng tổng hợp lỗi hàng loạt `XFrmCanhBaoCccdBatch` (1 batch SQL `ANY(:mabns)`, 0 N+1).
- 🐛: Khắc phục triệt để lỗi đồng bộ nhầm số Hộ chiếu sang trường CCCD trên HĐĐT tại `FrmCPhiBenhNhan` và `XFrmHoaDonTong`, giúp hạn chế từ chối từ cổng thuế mà vẫn giữ nguyên thông tin giấy tờ gốc tại Tiếp nhận.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1129
- 📗: Không thay đổi cấu trúc cơ sở dữ liệu (Zero-DDL); tối ưu `EXPLAIN (ANALYZE, BUFFERS)`: `Bitmap Index Scan on dmbenhnhan_idx_fees` (`0.180 ms`), `Index Scan using thuchi_idx_fees` (`0.065 ms`). Chi tiết tại [Mo-ta-fees-kiem-soat-cccd-hddt-1129.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-kiem-soat-cccd-hddt-1129.md).
- 📕: Vào `Hóa đơn điện tử → Cấu hình tham số → Cấu hình đặc thù` để bật/tắt khóa chặn CCCD tách bạch Viện phí / Nhà thuốc (mặc định TẮT; miễn trừ BN Hộ chiếu mặc định BẬT).
![So sánh Trước vs Sau sửa — BN Hộ chiếu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612170419-333_yc1129-compare-case1-vs-case2-clean.png)
![Cấu hình 4 CheckEdit trong XFrmHisOption](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612170413-327_yc1129-case4a-his-option-4-checkboxes.png)
![Hộp thoại cập nhật nhanh XFrmCapNhatCccdHddt — Chặn cứng vs Hợp lệ](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1129/202612170417-330_yc1129-compare-case5-case6-quick-update.png)
![Cảnh báo mềm Tầng 2 XMsgBox.Ques](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612170418-331_yc1129-case5b-tier2-soft-warning.png)
![Hộp thoại tổng hợp lỗi hàng loạt XFrmCanhBaoCccdBatch](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1129/202612170421-335_yc1129-case7b-batch-canh-bao-cccd.png)
![Tự động khóa checkbox đồng bộ dmbenhnhan trên BN Hộ chiếu / quốc tịch US](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1129/202612170420-334_yc1129-case6b-hochieu-khoa-dongbo-dmbenhnhan.png)
![Nút ba chấm trên BN Hộ chiếu bật XMsgBox.Ques xác nhận](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612170419-332_yc1129-case7a-nut-bacham-hochieu-clean.png)

## [v.3.26.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành `Fees.exe` liên kết với `HosFees.v.3.26.1217.0`, `HosFees.DataAccess.v.3.26.1217.0`, `OTH.Adapter.v.1.26.1217.0`, `OTH.XForms.v.1.26.1217.0` hỗ trợ tự đồng bộ/thu hồi `xml130` ngoại trú trong ~15–25 ms.
- 🐛: Đảm bảo khi thu tiền, hoàn trả, miễn giảm hoặc mở khóa chứng từ BHYT ngoại trú chưa in Phiếu 01 không làm phát sinh hồ sơ vàng; bệnh nhân Thu phí thuần short-circuit 0 lệnh DELETE.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/203
- 📗: Không thay đổi DDL mới trong EXE này. Mô tả: [Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md)
- 📕: Viện phí (`Fees.exe`) -> Thu chi trả / Miễn giảm / Mở khóa chứng từ / Ngoại trú theo tháng.
![E2E-4b Fees thu viện phí tự đồng bộ xml130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-203/debug-image-bhxh-fees-e2e4b-dongbo-xml130.png)

## [v.3.26.1216.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612161-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees / OTH.Adapter / HosFees.DataAccess / HosFees] Đồng bộ phát hành `Fees.exe` xử lý trọn vẹn thu viện phí nhà thuốc (`cauhinhmay.vpnhathuoc = 1`) cho bệnh nhân BANT thanh toán theo đợt (`namvien = 0, bant = 0`) và bệnh nhân Nội trú ra toa mua ngoài (`namvien = 1`, `noitru = 0`, `loaixn = 'xbb'`, `khoaduoc = 2`): đồng bộ khóa `(makb <-> maba)` xuyên suốt tải danh sách, tìm kiếm `makb`/`maba`, tải/thu/xóa chi phí thuốc, in hóa đơn `XRpt_HoaDonVPNhaThuoc`, HĐĐT `ApiHddt` và liên thông `Printer.exe` (`nhathuoc.kiemtradathu = 1`); tối ưu truy vấn `GetDsBenhNhan` qua `current.chungtu` (`chungtu_idx_fees`) đạt `15.7 ms – 44.3 ms` trên DB `35.3 GB – 65.3 GB` (nhanh hơn `84x – 1,592x`, `0` Seq Scan).
- 🐛: Khắc phục triệt để lỗi máy Viện phí nhà thuốc không lấy được thông tin thuốc bệnh nhân BANT thanh toán theo đợt (BHYT & Thu phí), ẩn bệnh nhân ở tab `Chưa thu` / qua ngày sau, nhân đôi 2 dòng bệnh nhân Nội trú trên lưới, thiếu mặt hàng khi in/xuất HĐĐT nhà thuốc, và không ảnh hưởng `psdangky.dathu` hay 3 menu trên máy Viện phí thường (`vpnhathuoc = 0`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1136
- 📗: Không thay đổi cấu trúc CSDL (`0` DDL/DML runtime, tương thích `PG 9.4+` đến `PG 11+`). Tham chiếu đặc tả liên quan: [Mo-ta-yeucau-1074-option-vpnhathuoc-loc-benh-nhan-chi-phi.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1074-option-vpnhathuoc-loc-benh-nhan-chi-phi.md).
- 📕: Trên `Fees.exe` (`cauhinhmay.vpnhathuoc = 1`) -> `Phiếu thu` -> `Ngoại trú` (`Thu phí nhà thuốc`): tìm kiếm theo `makb` hoặc `maba`, thu/in/xóa phiếu thu thuốc nhà thuốc BANT theo đợt & Nội trú toa mua ngoài ở cả 2 chế độ `MacDinh (0)` và `ChiNhaThuoc (1)`. Bằng chứng E2E thực tế (đã che 100% PII):
  - ![R1 — BANT theo đợt BHYT Trước & Sau khi vá](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1136/202612160428-100_1136-comp1-bantdot-before-after.png)
  - ![R1 — Lập phiếu thu BANT đợt & chuyển sang Đã thu](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1136/202612160429-079_1136-case2-bantdot-dathu-clean.png)
  - ![R1 — BANT Thu phí Trước & Sau khi vá](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1136/202612160428-101_1136-comp2-thuphibant-before-after.png)
  - ![R1 — Khử nhân đôi & lấy thuốc TMN BN Nội trú](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1136/202612160429-102_1136-comp3-noitru-dedup-before-after.png)
  - ![R1 — Liên thông Fees <-> Printer.exe khi Thu & Xóa chứng từ](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1136/202612160429-103_1136-comp4-printer-crossmodule.png)
  - ![R1 — Tương thích YEUCAU#1074 ChiNhaThuoc & Hồi quy máy Viện phí thường](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1136/202612160429-104_1136-comp5-case5-case6-regression.png)
  - ![R2 — E2E DB BV YDHDT TP.HCM (BHYT + Thu phí + P2-1 LoadInvoiItem)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1136/202612160750-122_1136-r2-comp1-ydhdt-bhy-thuphi.png)
  - ![R2 — E2E Hiệu năng 87.7 ms & Đa đối tượng trên DB BV YHCT Cần Thơ 35.3 GB](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1136/202612160750-123_1136-r2-comp2-yhct-35gb-multidt.png)

## [v.3.26.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612160-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosFees] Bổ sung `EnsureBenhNhanChiPhiLoaded()` nạp lại công nợ/chi phí trước khi kiểm tra `cantrutamung = 1` ở 6 nút lập phiếu và 4 hàm công nợ (`showTamUng`, `showHoanUng`, `showMienGiam`, `showThatThu`) (`R3`), luôn khôi phục `bLoadCPhi = true` sau `btnLamTuoi` / `FrmCPhiBenhNhan_Load` (`R2`), và đồng bộ 4 điểm phòng thủ (`R4`, `R5`, `R6`, `R1-makb`) trên `FrmCPhiBenhNhan`.
- 🐛: [HosFees] Khắc phục triệt để lỗi kẹt `bLoadCPhi = false` khi gõ tìm kiếm chưa Enter rồi bấm `Làm tươi` (`R2`) và lỗi bỏ qua cảnh báo hoàn ứng `cantrutamung = 1` / sai công nợ khi mở `Hoàn ứng`/`Tạm ứng` ngay sau khi gõ tìm kiếm (`R3`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1128
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [SỬA LỖI TÍNH SAI TỔNG PHÁT SINH THU TIỀN NỘI TRÚ BHYT CHẾ ĐỘ HDTHUDICHVU = 2](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-sua-loi-tinh-sai-tong-phat-sinh-thu-tien-noi-tru-bhyt-hdthudichvu-2.md)
- 📕: Đã kiểm chứng E2E thực địa trên `Fees.exe` (5/5 ca PASS: `R2`, `R3a`, `R3b`, `R6`, `E2E-9a`); áp dụng trực tiếp khi tìm kiếm, bấm `Làm tươi`, lập phiếu và thao tác công nợ (không cần cấu hình bổ sung).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/debug-image-fees-frmcphibenhnhan-load-bn-dau-tien.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/202612160311-131_e2e_pr645_r2_r6_proof_v2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/202612160311-132_e2e_pr645_r3_e2e9a_proof_v2.png)

## [v.3.26.1215.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612152-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosFees] Bổ sung kiểm tra `RowType.Record`, gán trực tiếp từ lưới, bảo vệ `RefeshBN` bằng `RowCount > 0` + fallback `CurrencyManager` và bọc khóa `bLoadCPhi = false` chống re-entry `SelectionChanged` trong `InitBenhNhan()`, return sớm khi `RowCount == 0` trong `click_BenhNhan()` và loại bỏ gọi lặp tại `FrmCPhiBenhNhan_Load` / `btnLamTuoi`.
- 🐛: [HosFees] Khắc phục triệt để nguy cơ re-entry khi `RefeshBN` đổi cột `tuyen` và tránh query DB lặp lại khi mở form / làm tươi.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1128
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [SỬA LỖI TÍNH SAI TỔNG PHÁT SINH THU TIỀN NỘI TRÚ BHYT CHẾ ĐỘ HDTHUDICHVU = 2](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-sua-loi-tinh-sai-tong-phat-sinh-thu-tien-noi-tru-bhyt-hdthudichvu-2.md)
- 📕: Áp dụng trực tiếp khi mở `Thu phí nội trú` và `Làm tươi` trên `Fees.exe` (không cần cấu hình bổ sung).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/debug-image-fees-frmcphibenhnhan-load-bn-dau-tien.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/debug-image-fees-frmmain-thuphinoitru-fullflow.jpg)

## [v.3.26.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612151-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosFees] Bỏ điều kiện thừa `SelectedItems.Count > 0` và mở rộng đồng bộ lưới–textbox trong `InitBenhNhan()` trên `FrmCPhiBenhNhan` để tự động nạp `ptthu`, `tuyen` cho bệnh nhân đầu tiên khi vào form hoặc đổi bộ lọc radio.
- 🐛: [HosFees] Sửa lỗi không load chi phí đồng chi trả (`ptthu = 0%`) và thiếu thông tin tuyến cho bệnh nhân đầu tiên trên `Thu phí nội trú` khi chuyển bộ lọc `Thu phí` sang `BHYT, Trẻ em` mà chưa click dòng trên `dgBenhNhan`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1128
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [SỬA LỖI TÍNH SAI TỔNG PHÁT SINH THU TIỀN NỘI TRÚ BHYT CHẾ ĐỘ HDTHUDICHVU = 2](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-sua-loi-tinh-sai-tong-phat-sinh-thu-tien-noi-tru-bhyt-hdthudichvu-2.md)
- 📕: Áp dụng trực tiếp khi mở `Thu phí nội trú` trên `Fees.exe` (không cần cấu hình bổ sung).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/debug-image-fees-frmcphibenhnhan-load-bn-dau-tien.png)

## [v.3.26.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612150-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees / OTH.Entity / OTH.Adapter / OTH.XForms / OTH.XForms.v.1.1 / HosFees] Bổ sung tùy chọn `current.coderun` (`hddt_allhisoption`, mặc định TẮT) chặn lập HĐĐT khi còn phiếu thu hợp lệ ngày cũ chưa lập HĐĐT, tách bạch độc lập Viện phí (`nhathuoc = 0`) và Nhà thuốc (`nhathuoc = 1`), dùng giờ server PostgreSQL + Cache RAM (0 SQL khi đã sạch trong ngày) và cho phép lập bù tuần tự từ ngày cũ nhất.
- 🐛: Bảo toàn 100% phiếu thu vừa lưu khi tự động lập lúc lưu/in bị chặn; không dùng giờ máy trạm local; không chặn thay thế (`synchddt != 0`) và hủy hóa đơn (`DeleteInv`); tự gỡ chặn mượt sau khi đồng bộ xong ngày cũ mà không cần mở lại phần mềm.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1116
- 📗: Không thay đổi DDL (`0` DDL runtime); mở rộng JSON `current.coderun` (`code = 'hddt_allhisoption'`). Thực hiện theo mô tả [OPTION CHẶN LẬP HÓA ĐƠN ĐIỆN TỬ KHI CÒN PHIẾU THU NGÀY CŨ CHƯA LẬP HĐĐT](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-chan-lap-hddt-ngay-cu-1116.md)
- 📕: Bật/tắt tại `Hóa đơn điện tử` → `Cấu hình tham số` → tab `Cấu hình đặc thù`; kiểm thử E2E đủ cả Viện phí & Nhà thuốc (0 hóa đơn thật):
  - Cấu hình `XFrmHisOption`: ![XFrmHisOption So sánh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmhisoption-chanhddt-sosanh-24px.png)
  - Đối chiếu Viện phí: ![Viện phí So sánh song song](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmsync-vienphi-sosanh-songsong-24px.png)
  - Đối chiếu Nhà thuốc: ![Nhà thuốc So sánh song song](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmsync-nhathuoc-sosanh-songsong-24px.png)
- 🐛: `[OTH.Adapter / OTH.PAY.ViettinBank.Admin]` Khử trùng phòng thủ bảng kê `pay.exchanges` theo `(transactionid, processingcode, COALESCE(pay_type, ''))` (giữ bản ghi `ngay` sớm nhất, bảo toàn 100% dòng có `transactionid` rỗng) giúp màn hình `Quản lý giao dịch Viettinbank` và 4 mẫu in không bị nhân đôi giao dịch QR VietinBank (`480,000 → 960,000`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/198
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL tầng C#). Thực hiện theo mô tả [KHỬ TRÙNG PHÒNG THỦ BẢNG KÊ PAY.EXCHANGES (QR VIETINBANK) TẦNG ĐỌC C#](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-khu-trung-phong-thu-pay-exchanges-qr-vietinbank-198.md)
- 📕: Vào `Bảng kê` → `Thanh toán không tiền mặt` → `Viettinbank - Báo cáo giao dịch`; kiểm thử E2E trên `Fees.exe` thật (DB vẫn giữ nguyên 2 cặp dòng trùng):
  - Tổng hợp theo bệnh nhân 15/12/2026 (`960k → 480k`): ![Tab Tổng hợp BN 15/12/2026](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-198/202612150939-207_debug-image-fees-xfrmexchanges-tonghopbn-20261215-before-after.png)
  - Tab Thanh toán 15/12/2026 (`3 dòng / 1,440k → 2 dòng / 960k`): ![Tab Thanh toán 15/12/2026](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-198/202612150939-208_debug-image-fees-xfrmexchanges-thanhtoan-20261215-before-after.png)
  - Ca lịch sử 22/10/2026 (`70k → 35k`): ![Ca lịch sử 22/10/2026](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-198/202612150939-209_debug-image-fees-xfrmexchanges-tonghopbn-20261022-before-after.png)

## [v.3.26.1213.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612134-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612134-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612134-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees / OTH.Entity / OTH.Adapter / OTH.XForms / OTH.XForms.v.1.1 / HosFees] Bổ sung tùy chọn `current.coderun` (`hddt_allhisoption`, mặc định TẮT) chặn lập HĐĐT khi còn phiếu thu hợp lệ ngày cũ chưa lập HĐĐT, tách bạch độc lập Viện phí (`nhathuoc = 0`) và Nhà thuốc (`nhathuoc = 1`), dùng giờ server PostgreSQL + Cache RAM (0 SQL khi đã sạch trong ngày) và cho phép lập bù tuần tự từ ngày cũ nhất.
- 🐛: Bảo toàn 100% phiếu thu vừa lưu khi tự động lập lúc lưu/in bị chặn; không dùng giờ máy trạm local; không chặn thay thế (`synchddt != 0`) và hủy hóa đơn (`DeleteInv`); tự gỡ chặn mượt sau khi đồng bộ xong ngày cũ mà không cần mở lại phần mềm.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1116
- 📗: Không thay đổi DDL (`0` DDL runtime); mở rộng JSON `current.coderun` (`code = 'hddt_allhisoption'`). Thực hiện theo mô tả [OPTION CHẶN LẬP HÓA ĐƠN ĐIỆN TỬ KHI CÒN PHIẾU THU NGÀY CŨ CHƯA LẬP HĐĐT](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-chan-lap-hddt-ngay-cu-1116.md)
- 📕: Bật/tắt tại `Hóa đơn điện tử` → `Cấu hình tham số` → tab `Cấu hình đặc thù`; kiểm thử E2E đủ cả Viện phí & Nhà thuốc (0 hóa đơn thật):
  - Cấu hình `XFrmHisOption`: ![XFrmHisOption So sánh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmhisoption-chanhddt-sosanh-24px.png)
  - Đối chiếu Viện phí: ![Viện phí So sánh song song](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmsync-vienphi-sosanh-songsong-24px.png)
  - Đối chiếu Nhà thuốc: ![Nhà thuốc So sánh song song](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmsync-nhathuoc-sosanh-songsong-24px.png)

## [v.3.26.1213.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612133-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612133-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612133-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp `DH.ChuKySo v.24.26.1213.1` & `XtraRPT v.3.26.1213.1` cho phân hệ Viện phí (`Fees`), hỗ trợ ký số XML BHXH 130 / Check-in / CT07 & phiếu viện phí song song SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) với timeout `120s`.
- 🐛: Khắc phục lỗi hardcode `["loai"] = 0` trong luồng QT10 `kyTheoQuyTrinh` trên `XtraRPT` (đọc động `loai` từ `current.dmcts`), chuyển `MessageBox.Show` sang `XMsgBox` trên `DH.ChuKySo`, và đồng bộ bản vá `TOLAPTRINH#177` (keepAlive, cache JWT `id_token`, retry nhanh `300ms` chống `read ECONNRESET` giờ cao điểm khi xuất XML4750).
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104) | [hdhiswork/TOLAPTRINH#177](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/177) | [PR C# #575](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/575) | [PR NodeJS #11](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/11)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); dùng chung `cks.url = http://<server>:8440` và `current.dmcts` (`COALESCE(loai, 0)`). Thực hiện theo mô tả [Tích hợp chữ ký số Viettel MySign & tối ưu dịch vụ ký số chung](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1104-tich-hop-cks-viettel-mysign.md).
- 📕: Xuất và ký số XML 130 / Check-in / CT07 gửi Cổng BHXH bằng SoftDream hoặc Viettel MySign ổn định, tương thích 100% `.NET SignedXml`.
![Kết quả E2E 8/8 PASS trên môi trường HIS thật](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-dhchukyso-e2ehis-kyso-viettel-live.png)

## [v.3.26.1213.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612132-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees] Đồng bộ bản phát hành `Fees.exe` tích hợp tùy chọn cấu hình mới `optionOnModuleFees` (`v_VPNhaThuoc_LocBenhNhanChiPhi`: `0 - Mặc định (như hiện tại)` / `1 - Chỉ lấy danh sách bệnh nhân và chi phí thuộc nhà thuốc`) từ các thư viện `OTH.Entity`, `OTH.Adapter`, `OTH.XForms.v.1.0`, `HosFees.DataAccess` và `HosFees` cho máy trạm Viện phí nhà thuốc (`cauhinhmay.vpnhathuoc = 1`).
- 🐛: Khắc phục 4 bất cập khi bật tùy chọn mới (loại bỏ BN không có chi phí nhà thuốc, phân loại đúng toa bán lẻ `xbl` và ngoại trú `xbb` theo `current.pshdxn`, hiển thị đầy đủ BN `BHYT, Trẻ em` có `psphaitra = 0`), bảo toàn 100% logic mặc định và công thức tính chi phí.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1074
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime, lưu JSON trong `current.coderun` mã `optionOnModuleFees`). Tài liệu đặc tả DH-02: [Mo-ta-yeucau-1074-option-vpnhathuoc-loc-benh-nhan-chi-phi.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1074-option-vpnhathuoc-loc-benh-nhan-chi-phi.md)
- 📕: Mở cấu hình tại `Fees` → Menu **Tiện ích** → **Cấu hình tham số** (`XFrmOptionFees`) → Tab **Cấu hình chung**; kiểm chứng E2E thực tế A/B và `EXPLAIN (ANALYZE, BUFFERS)` 0 Seq Scan.
### So sánh trực quan Trước / Sau (Bên trái: Mặc định = 0 | Bên phải: Option mới = 1)
![So sánh 1 — Radio Chưa thu (Thu phí)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1074/202612130350-e2e-1074-compare-1-chuathu.png)
![So sánh 2 — Radio Đã thu (Thu phí)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1074/202612130350-e2e-1074-compare-2-dathu.png)
![So sánh 3 — Đối chiếu tính toán chi phí khớp 100%](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1074/202612130350-e2e-1074-compare-3-chiphi.png)
### Hình ảnh chi tiết cấu hình & kiểm chứng BHYT / Ngoại trú
![Cấu hình XFrmOptionFees — Giá trị 0 Mặc định](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1074/202612130350-e2e-1074-a0-option-macdinh.png)
![Cấu hình XFrmOptionFees — Giá trị 1 Chỉ lấy danh sách BN và chi phí thuộc nhà thuốc](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1074/202612130350-e2e-1074-b0-option-chinhathuoc.png)
![BHYT Đã thu — Hiển thị đầy đủ BN BHYT có psphaitra = 0](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1074/202612130350-e2e-1074-b3-bhyt-dathu-2911-option1.png)
![Ngoại trú Thu phí Chưa thu — Hiển thị đúng BN dk.dathu = 1 chưa đóng thuốc NT](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1074/202612130350-e2e-1074-b4-ngay28-chuathu-option1.png)
![Ngoại trú BHYT Chưa thu — Hiển thị đầy đủ BN BHYT psphaitra = 0 và dk.dathu = 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1074/202612130350-e2e-1074-b5-ngay28-bhyt-chuathu-option1.png)

## [v.3.26.1213.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp chữ ký số Viettel MySign (`loai = 1`) và hỗ trợ chạy song song đa nhà cung cấp (SoftDream `loai = 0` + Viettel MySign `loai = 1`) cho phân hệ Viện phí (`Fees`, tích hợp `DH.ChuKySo v.24.26.1213.0` cho ký số XML BHXH 130 / Check-in / CT07).
- 🐛: Nâng timeout ký XML BHXH lên `120s` và đảm bảo XML ký bằng Viettel MySign (`XMLDSig`) hợp lệ 100% khi xác thực `.NET SignedXml`.
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104#issuecomment-60095 (hdhiswork/YEUCAU#1104)) | [PR C# #525](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/525) | [PR NodeJS #10](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/10)
- 📗: Không thay đổi cấu trúc CSDL; dùng chung `cks.url` và `current.dmcts` (`xml = 1`, `loai = 0` SoftDream hoặc `loai = 1` Viettel MySign).
- 📕: Xuất và ký số XML 130 / Check-in BHXH bằng Viettel MySign tương thích hoàn toàn với cổng giám định BHXH.
  ![Kết quả E2E 8/8 PASS trên môi trường HIS thật (gồm XML 130 & Check-in)](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-dhchukyso-e2ehis-kyso-viettel-live.png)

## [v.3.26.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612130-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.PAY.ViettinBank.Admin] Phát hành đồng bộ `Fees.exe` cải tiến UX màn hình `XFrmConfigDh01` (`Cấu hình kết nối Firebase dh01`): tự động trích xuất `databaseURL` & `Secret` ngay khi dán JSON vào Cách 1 (hoặc dán nhầm vào ô `txtDatabaseUrl`) và tự trích xuất dự phòng ngay khi bấm `Lưu cấu hình` / `Kiểm tra kết nối` 1 click.
- 🐛: Khắc phục lỗi báo `databaseURL phải bắt đầu bằng https://.` khi dán JSON vào Cách 1 rồi bấm thẳng `Lưu cấu hình` chưa bấm nút `Trích xuất`; hiển thị rõ lỗi JSON bằng `XMsgBox.Warn` nếu chuỗi JSON không hợp lệ và bảo toàn 100% nút `btnParseJson` cùng chế độ nhập tay Cách 2.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1132
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-kiem-tra-giao-dich-qr-bi-sot-dh01-bang-ke-exchanges.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-kiem-tra-giao-dich-qr-bi-sot-dh01-bang-ke-exchanges.md)
- 📕: Đã kiểm chứng Build Release 0 errors (`OTH.PAY.ViettinBank.Admin` & `Fees`) và Automated Unit + WinForms UI Test 24/24 PASS đủ 6 kịch bản.

## [v.3.26.1212.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612121-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Đợt 2 — Misa HĐĐT hỗn hợp DLL+Web (`OTH.Adapter`, `OTH.XForms`, `HosFees`)] Tổng hợp phát hành Đợt 2 cho `Fees.exe`: lazy-init Misa DLL, vá `WhenPrintThuchi` trên `XFrmVPNhaThuoc`, chuẩn hóa `nhathuoc` + chặn trộn lẫn VP/NT trên `XFrmHoaDonTong`/`XFrmHoaDonTongTheoBN` bằng `XMsgBox.Warn`, bỏ hardcode `GetVSendInv(0)`, và tự động làm mới cache `ApiHddt` trên toàn bộ form thu phí & đồng bộ ngay sau khi lưu `XFrmHisOption`.
- 🐛: Vá dead-code `WhenPrintThuchi` Nhà thuốc, lệch kênh Hóa đơn tổng và lỗi cache `ApiHddt` cũ trên các form `Fees` sau khi đổi cấu hình HĐĐT.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1113 | https://i.dh-his.com/hdhiswork/YEUCAU/issues/1113#issuecomment-60054 (hdhiswork/YEUCAU#1113)
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-fees-misa-hddt-hon-hop-dll-web-1113.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-misa-hddt-hon-hop-dll-web-1113.md)
- 📕: Phân hệ `Fees` phát hành đồng thời hóa đơn Viện phí qua Misa DLL (API v3) và Nhà thuốc MTT qua Misa Web (meInvoice) (cả 2 chiều), bảo toàn 100% khách hàng cũ.
![XFrmHisOption — Tương thích ngược mặc định Theo cấu hình chung (Nhóm 2)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-tuong-thich-nguoc-misa-1113.png)
![XFrmHisOption — Cấu hình hỗn hợp VP=Misa DLL / NT=Misa Web MTT](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-cau-hinh-hon-hop-vp-dll-nt-web-1113.png)
![XFrmHisOption — Kiểm tra kết nối Misa Web thành công](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-kiem-tra-ket-noi-misaweb-1113.png)
![XFrmSync — Phát hành hóa đơn Viện phí qua Misa DLL (API v3)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmsync-phat-hanh-vp-misa-dll-1113.png)
![XFrmSync — Phát hành hóa đơn Nhà thuốc MTT qua Misa Web (meInvoice)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmsync-phat-hanh-nt-misa-web-mtt-1113.png)
![XFrmHisOption — Nhóm 1 không dùng Misa ẩn hoàn toàn cụm cấu hình Misa](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-nhom1-khong-dung-misa-1113.png)

## [v.3.26.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612120-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees/Hddt] Hỗ trợ đồng bộ HĐĐT Misa hỗn hợp DLL (API v3) + Web (meInvoice) 2 chiều giữa Viện phí và Nhà thuốc theo Phương án 2 (`OTH.Entity` + `OTH.Adapter` + `OTH.XForms`), bảo toàn 100% khách hàng cũ (`TheoCauHinhChung = 0`) và ẩn hoàn toàn cụm cấu hình Misa với bệnh viện dùng nhà cung cấp khác; bổ sung nút `Kiểm tra kết nối` Misa Web và nhãn trạng thái hỗn hợp `Misa: VP [DLL] | NT [Web]` trên `XFrmSync`.
- 🐛: Vá lỗi fallback `urlPortal` Nhà thuốc, lỗi `PassCode` ký số riêng Nhà thuốc, rẽ nhánh `DeleteInv` cho Misa Web, tách cờ MTT giữa chế độ hỗn hợp và Misa Web cũ, nạp lại cấu hình tức thì sau khi lưu và che kín mật khẩu/`ClientSecret` trên giao diện & log diff.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1113
- 📗: Không thay đổi DDL (`0` DDL runtime); mở rộng tương thích ngược JSON `current.coderun` (`code = 'hddt_allhisoption'`). Đặc tả DH-02: [Mo-ta-fees-misa-hddt-hon-hop-dll-web-1113.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-misa-hddt-hon-hop-dll-web-1113.md).
- 📕: Phân hệ Viện phí `Fees` → Menu `Hóa đơn điện tử` → `Cấu hình tham số` (`XFrmHisOption`) & `Đồng bộ hóa đơn cuối ngày` (`XFrmSync`). Bằng chứng E2E thực tế:
  - ![Phát hành VP qua Misa DLL](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmsync-phat-hanh-vp-misa-dll-1113.png)
  - ![Phát hành NT MTT qua Misa Web](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmsync-phat-hanh-nt-misa-web-mtt-1113.png)

<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612110-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter, OTH.PAY.ViettinBank.Admin] Bổ sung chức năng `Kiểm tra giao dịch bị sót` từ Firebase `dh01` và đưa lại vào bảng kê `pay.exchanges` ngay trên màn hình `Quản lý giao dịch Viettinbank` (`XFrmExchanges`), hỗ trợ cấu hình Zero-Config qua `current.coderun['qrcode_dh01']` (chỉ Admin), đối soát batch 0 N+1 theo 3 nhóm màu sắc, đồng bộ chống trùng và tự động cập nhật biên lai `current.thuchi` bị sót.
- 🐛: [OTH.Adapter, OTH.PAY.ViettinBank.Admin] Tối ưu truy vấn `GetExchangesReports` sang range SARGable trên cột `ngay` (khử `CAST(ngay AS DATE)`) và chuẩn hóa khóa `pan` trong `GroupBy` tab `Tổng hợp theo bệnh nhân` trên `XFrmExchanges`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1132 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/542
- 📗: Không thay đổi DDL (0 DDL runtime); lưu cấu hình `dh01` tại `current.coderun['qrcode_dh01']`. Xem [Mô tả kỹ thuật DH-02](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-kiem-tra-giao-dich-qr-bi-sot-dh01-bang-ke-exchanges.md) và [Hướng dẫn sử dụng & triển khai](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Huong-dan-su-dung-kiem-tra-giao-dich-qr-bi-sot-dh01.md).
- 📕: Trên `Fees.exe` -> mở `Quản lý giao dịch Viettinbank` -> chọn `Từ ngày`/`Đến ngày` -> bấm `Kiểm tra giao dịch bị sót` -> rà soát 3 nhóm đối soát -> bấm `Đưa vào bảng kê`. **Lưu ý triển khai:** Bắt buộc cấu hình `qrListener` có đẩy dữ liệu lên Firebase `dh01` và Admin nạp `qrcode_dh01` qua nút `Cấu hình dh01` (dùng chung toàn viện) để quét đầy đủ giao dịch từ ngân hàng.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/qr-dh01-reconcile/202612111218-105_debug-image-fees-xfrmexchanges-01-truoc-dong-bo.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/qr-dh01-reconcile/202612111219-106_debug-image-fees-xfrmcheckmissingqr-02-phat-hien-4-gd-sot.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/qr-dh01-reconcile/202612111224-108_debug-image-fees-xfrmexchanges-03-sau-dong-bo-tonghop.png)
![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/qr-dh01-reconcile/202612111221-107_debug-image-fees-frmcphibenhnhan-04-kiem-chung-bl-0138941-sau-dong-bo.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/qr-dh01-reconcile/202612111225-109_debug-image-fees-xfrmcheckmissingqr-05-kiem-chung-chong-trung-lan-2.png)

## [v.3.26.1210.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612101-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosFees] Phân hoạch bộ lọc biên lai (`ThemDV_2_0_NoDV`, `ChinhDV_2_0_NoDV`) và hóa đơn dịch vụ (`ChinhDV_2_0_DV`) theo đối tượng `rdBHYT.Checked` trên `FrmCPhiBenhNhan` khi cấu hình `hdthudichvu = 2`, `hdthudichvutp = 0`.
- 🐛: [HosFees] Sửa lỗi cộng đúp chi phí thu phí (`dtbhyt NOT IN (1,2)`) vào cả Hóa đơn và Biên lai khi thu tiền bệnh nhân nội trú BHYT (`ptthu > 0`), làm sai `Tổng PS`, `Còn nợ` và chặn chức năng `Hoàn ứng`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1128
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [SỬA LỖI TÍNH SAI TỔNG PHÁT SINH THU TIỀN NỘI TRÚ BHYT CHẾ ĐỘ HDTHUDICHVU = 2](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-sua-loi-tinh-sai-tong-phat-sinh-thu-tien-noi-tru-bhyt-hdthudichvu-2.md)
- 📕: Áp dụng khi thu tiền nội trú BHYT trên `Fees.exe` với cấu hình `hdthudichvu = 2`, `hdthudichvutp = 0` (không cần cấu hình bổ sung).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/debug-image-fees-frmcphibenhnhan-tongps-noitru-direct.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/debug-image-fees-frmmain-thuphinoitru-fullflow.jpg)

## [v.3.26.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612100-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter] Hoàn thiện dữ liệu JSON hóa đơn điện tử VAT M-Invoice cho phiếu thu Nhà thuốc (cấu hình Chi tiết hàng hóa với VAT chung / VAT danh mục thuốc) và tổng tiền trước thuế ở phần header hóa đơn.
- 🐛: [OTH.Adapter] Sửa lỗi khi lập hóa đơn VAT M-Invoice phiếu nhà thuốc chi tiết: điều chỉnh `stt_rec0` bắt đầu từ `1` (thay vì `0`) và bổ sung đầy đủ `details.data[*].inv_TotalAmountWithoutVat`, `details.data[*].inv_vatAmount`, `data[*].inv_TotalAmountWithoutVat`, `data[*].inv_vatAmount` (thay vì `0`) để bản thể hiện hóa đơn hiển thị đúng cột STT và cột Thành tiền.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1091#issuecomment-57742 (hdhiswork/YEUCAU#1091) | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/498
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [BỔ SUNG TÙY CHỌN PHÁT HÀNH KÝ SỐ SAVESIGN VÀ TRUYỀN inv_nguoilap CHO HÓA ĐƠN ĐIỆN TỬ VAT M-INVOICE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1091-vat-minvoice-savesign-inv-nguoilap.md)
- 📕: Áp dụng trực tiếp khi lập/đồng bộ hóa đơn điện tử Nhà thuốc trên `Fees.exe` và `HospitalPrinter.exe` với cấu hình **Chi tiết hàng hóa với VAT chung** hoặc **Chi tiết hàng hóa với VAT nhập trên danh mục thuốc** (không cần cấu hình bổ sung).
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms] Bổ sung tùy chọn phát hành ký số server `/api/InvoiceApi78/SaveSign` (giữ mặc định `/api/InvoiceApi78/Save`) trên tab `Thông tin kết nối API - VAT M-Invoice` của `XFrmHisOption` và truyền trường `inv_nguoilap` vào JSON gửi M-Invoice theo cấu hình tài khoản lập hóa đơn sẵn có (`VUserCreateInvoice`: Không sử dụng / Tài khoản lập phiếu thu / Tài khoản đăng nhập HIS).
- 🐛: [OTH.Entity, OTH.Adapter] Khắc phục lỗi deserialize khi cổng M-Invoice trả `"shdon": null` ở chế độ `/Save` và bổ sung retry 1 lần khi hết hạn token 401 (`IsRunAgain`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1091 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/498
- 📗: Không thay đổi DDL/DML CSDL (lưu JSON trong `current.coderun` `hddt_allhisoption`). Thực hiện theo mô tả [BỔ SUNG TÙY CHỌN PHÁT HÀNH KÝ SỐ SAVESIGN VÀ TRUYỀN inv_nguoilap CHO HÓA ĐƠN ĐIỆN TỬ VAT M-INVOICE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1091-vat-minvoice-savesign-inv-nguoilap.md)
- 📕: **Hướng dẫn cấu hình trên `Fees.exe` (áp dụng chung cho cả Viện phí `Fees.exe` & Nhà thuốc `HospitalPrinter.exe`):** (1) Đăng nhập `Fees.exe` -> mở **Cấu hình hóa đơn điện tử** (`XFrmHisOption`) -> nhấn **Chỉnh**; (2) Tại tab **Thông tin kết nối API - VAT M-Invoice** -> nhóm **Tùy chọn áp dụng** -> chọn `Phát hành hóa đơn - Không ký số (/api/InvoiceApi78/Save)` (mặc định) hoặc `Phát hành và ký số server (/api/InvoiceApi78/SaveSign)` (đơn vị ký số server như CDC Cần Thơ); (3) Tại tab **Cấu hình sử dụng** -> sub-tab **Cấu hình đặc thù** -> nhóm **Cấu hình tài khoản lập hóa đơn trên cổng Portal** -> chọn nguồn tài khoản truyền vào `inv_nguoilap` (`Không sử dụng` / `Dùng tài khoản lập phiếu thu trên HIS` / `Dùng tài khoản gửi phiếu thu lên Portal — tài khoản đăng nhập`); (4) Nhấn **Lưu**, tắt và mở lại `Fees.exe` và `HospitalPrinter.exe` để áp dụng.
- ✨: [HosFees] Bổ sung tham số `tamungtuin_lienin` (`pLienIn`) cho Phiếu Tạm ứng tự in và bổ sung `pPhatSinh`, `pTamUng`, `pConDu` cho Phiếu Hoàn ứng tự in.
- 🐛: [HosFees] Khắc phục lỗi `kointructiep.TUvaHU = 1` bỏ qua `solientamung` khiến phiếu tạm ứng chỉ in 1 tờ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1079 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/473
- 📗: Đăng ký tham số `tamungtuin_lienin` trong `current.system` (module `5`).
- 📕: Xem chi tiết hướng dẫn thiết kế trang in và cấu hình tham số tại [Mo-ta-bo-sung-lien-in-tam-ung-va-cong-no-hoan-ung-issue-1079.md](../../Mo-ta-he-thong/FEES/Mo-ta-bo-sung-lien-in-tam-ung-va-cong-no-hoan-ung-issue-1079.md).
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1079/debug-image-fees-frmtamung-lienin-va-congno.jpg)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-frmmain-fullflow.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-vatminvoice-e2e-summary.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-taikhoan-laphoadon.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-vatminvoice-save-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-vatminvoice-savesign.png)
- ✨: [HosFees] Phân hoạch bộ lọc biên lai (ThemDV_2_0_NoDV, ChinhDV_2_0_NoDV) và hóa đơn dịch vụ (ChinhDV_2_0_DV) theo đối tượng dBHYT.Checked trên FrmCPhiBenhNhan khi cấu hình hdthudichvu = 2, hdthudichvutp = 0.
- 🐛: [HosFees] Sửa lỗi cộng đúp chi phí thu phí (dtbhyt NOT IN (1,2)) vào cả Hóa đơn và Biên lai khi thu tiền bệnh nhân nội trú BHYT (ptthu > 0), làm sai Tổng PS, Còn nợ và chặn chức năng Hoàn ứng.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1128 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/522
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [SỬA LỖI TÍNH SAI TỔNG PHÁT SINH THU TIỀN NỘI TRÚ BHYT CHẾ ĐỘ HDTHUDICHVU = 2](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-sua-loi-tinh-sai-tong-phat-sinh-thu-tien-noi-tru-bhyt-hdthudichvu-2.md)
- 📕: Áp dụng khi thu tiền nội trú BHYT trên Fees.exe với cấu hình hdthudichvu = 2, hdthudichvutp = 0 (không cần cấu hình bổ sung).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/debug-image-fees-frmcphibenhnhan-tongps-noitru-direct.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1128/debug-image-fees-frmmain-thuphinoitru-fullflow.jpg)

## [v.3.26.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện QĐ 3556/QĐ-BYT & XML 130-4750 sau PR #508 (`HosFees.BusinessLogic v3.26.1208.2`, `OTH.Adapter v1.26.1209.1`, `OTH.Entity v1.26.1209.0`): hỗ trợ tính và cấn trừ trần 6 tháng lương cơ sở (6 TLCS) tách riêng cho bệnh nhân nội trú 2 thẻ BHYT trong cùng đợt khám, đồng bộ `COALESCE(NULLIF(nt.tongtienbn_luyke, 0), dk.tongtienbn_luyke, 0)` và `COALESCE(nt.ngay5nam, dk.ngay5nam)`.
- 🐛: Khắc phục lỗi đọc nhầm `nt.tongtienbn_luyke = 0` che mất lũy kế từ `psdangky` (`P1-1`), lỗi tính chung tỷ lệ thẻ 1 và thiếu giảm `ThucThuBH_BH2` trên ca 2 thẻ BHYT (`P1-2 / REG-4`), và chặn sớm trước SQL 3556 khi `V_APDUNG_QD3556 = NotUse` tránh crash ở DB chưa nâng cấp.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-58044 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới tại module EXE. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `Fees.exe` -> `FrmCPhiBenhNhan`: đối soát trần 6 TLCS (ngoại trú 1 thẻ & nội trú 2 thẻ BHYT) và tương thích ngược `V_APDUNG_QD3556 = NotUse`.

## [v.3.26.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612080-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter] Hoàn thiện dữ liệu JSON hóa đơn điện tử VAT M-Invoice cho phiếu thu Nhà thuốc (cấu hình Chi tiết hàng hóa với VAT chung / VAT danh mục thuốc) và tổng tiền trước thuế ở phần header hóa đơn.
- 🐛: [OTH.Adapter] Sửa lỗi khi lập hóa đơn VAT M-Invoice phiếu nhà thuốc chi tiết: điều chỉnh `stt_rec0` bắt đầu từ `1` (thay vì `0`) và bổ sung đầy đủ `details.data[*].inv_TotalAmountWithoutVat`, `details.data[*].inv_vatAmount`, `data[*].inv_TotalAmountWithoutVat`, `data[*].inv_vatAmount` (thay vì `0`) để bản thể hiện hóa đơn hiển thị đúng cột STT và cột Thành tiền.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1091#issuecomment-57742 (hdhiswork/YEUCAU#1091) | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/498
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [BỔ SUNG TÙY CHỌN PHÁT HÀNH KÝ SỐ SAVESIGN VÀ TRUYỀN inv_nguoilap CHO HÓA ĐƠN ĐIỆN TỬ VAT M-INVOICE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1091-vat-minvoice-savesign-inv-nguoilap.md)
- 📕: Áp dụng trực tiếp khi lập/đồng bộ hóa đơn điện tử Nhà thuốc trên `Fees.exe` và `HospitalPrinter.exe` với cấu hình **Chi tiết hàng hóa với VAT chung** hoặc **Chi tiết hàng hóa với VAT nhập trên danh mục thuốc** (không cần cấu hình bổ sung).
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-vatminvoice-e2e-summary.png)

## [v.3.26.1207.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612072-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612072-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612072-NasDHSolutions.json)</sup></sup></sub>
- ✨: Build và phát hành đồng bộ `Fees.exe` với bộ thư viện QĐ 3556 mới (`OTH.Entity`, `DH.PublicCLS`, `OTH.Adapter`, `HosFees.BusinessLogic`, `HosFees`).
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Không thay đổi cấu trúc CSDL. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `Fees.exe` đồng bộ phiên bản DLL QĐ 3556 mới nhất (thu ngân, áp trần 6 TLCS).

## [v.3.26.1207.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612071-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms] Bổ sung tùy chọn phát hành ký số server `/api/InvoiceApi78/SaveSign` (giữ mặc định `/api/InvoiceApi78/Save`) trên tab `Thông tin kết nối API - VAT M-Invoice` của `XFrmHisOption` và truyền trường `inv_nguoilap` vào JSON gửi M-Invoice theo cấu hình tài khoản lập hóa đơn sẵn có (`VUserCreateInvoice`: Không sử dụng / Tài khoản lập phiếu thu / Tài khoản đăng nhập HIS).
- 🐛: [OTH.Entity, OTH.Adapter] Khắc phục lỗi deserialize khi cổng M-Invoice trả `"shdon": null` ở chế độ `/Save` và bổ sung retry 1 lần khi hết hạn token 401 (`IsRunAgain`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1091 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/498
- 📗: Không thay đổi DDL/DML CSDL (lưu JSON trong `current.coderun` `hddt_allhisoption`, mặc định `Save`). Thực hiện theo mô tả [BỔ SUNG TÙY CHỌN PHÁT HÀNH KÝ SỐ SAVESIGN VÀ TRUYỀN inv_nguoilap CHO HÓA ĐƠN ĐIỆN TỬ VAT M-INVOICE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1091-vat-minvoice-savesign-inv-nguoilap.md)
- 📕: **Hướng dẫn cấu hình trên `Fees.exe` (áp dụng chung cho cả Viện phí `Fees.exe` & Nhà thuốc `HospitalPrinter.exe`):** (1) Đăng nhập `Fees.exe` -> mở **Cấu hình hóa đơn điện tử** (`XFrmHisOption`) -> nhấn **Chỉnh**; (2) Tại tab **Thông tin kết nối API - VAT M-Invoice** -> nhóm **Tùy chọn áp dụng** -> chọn `Phát hành hóa đơn - Không ký số (/api/InvoiceApi78/Save)` (mặc định) hoặc `Phát hành và ký số server (/api/InvoiceApi78/SaveSign)` (đơn vị ký số server như CDC Cần Thơ); (3) Tại tab **Cấu hình sử dụng** -> sub-tab **Cấu hình đặc thù** -> nhóm **Cấu hình tài khoản lập hóa đơn trên cổng Portal** -> chọn nguồn tài khoản truyền vào `inv_nguoilap` (`Không sử dụng` / `Dùng tài khoản lập phiếu thu trên HIS` / `Dùng tài khoản gửi phiếu thu lên Portal — tài khoản đăng nhập`); (4) Nhấn **Lưu**, tắt và mở lại `Fees.exe` và `HospitalPrinter.exe` để áp dụng.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-vatminvoice-save-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-vatminvoice-savesign.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-taikhoan-laphoadon.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-vatminvoice-e2e-summary.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-frmmain-fullflow.png)

## [v.3.26.1207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật và phát hành đồng bộ `Fees.exe` cùng các bản vá QĐ 3556/4750 (`OTH.Entity`, `OTH.Adapter`, `HosFees.BusinessLogic`).
- 🐛: Khắc phục thiếu bản build mới cho `Fees.exe` sau khi cập nhật `HosFees.BusinessLogic` và cụm sửa lỗi QĐ 3556/4750.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57096 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới trên phân hệ Thu phí. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: Viện phí -> Thu phí nội trú / Xuất bảng kê QĐ 3556 sử dụng đồng bộ DLL mới nhất.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-fees-frmthuphinoitru-cantru6tlcs.jpg)
- ✨: [HosFees] Bổ sung tham số `tamungtuin_lienin` (`pLienIn`) cho Phiếu Tạm ứng tự in và bổ sung `pPhatSinh`, `pTamUng`, `pConDu` cho Phiếu Hoàn ứng tự in.
- 🐛: [HosFees] Khắc phục lỗi `kointructiep.TUvaHU = 1` bỏ qua `solientamung` khiến phiếu tạm ứng chỉ in 1 tờ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1079 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/473
- 📗: Đăng ký tham số `tamungtuin_lienin` trong `current.system` (module `5`).
- 📕: Xem chi tiết hướng dẫn thiết kế trang in và cấu hình tham số tại [Mo-ta-bo-sung-lien-in-tam-ung-va-cong-no-hoan-ung-issue-1079.md](../../Mo-ta-he-thong/FEES/Mo-ta-bo-sung-lien-in-tam-ung-va-cong-no-hoan-ung-issue-1079.md).
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1079/debug-image-fees-frmtamung-lienin-va-congno.jpg)

## [v.3.26.1204.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612042-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp DLL: DH.PublicCLS] Đóng gói lại `Fees.exe` với hotfix N1–N3 của `DH.PublicCLS` (YEUCAU #1081): sửa tên cột ngày `ngaygio`/`ngaykcb` khi fallback chẩn đoán từ `qtdieutri`/`khambenh`, chuẩn hóa kiểm tra hóa đơn tách theo `hdthudichvu = 1/2/3/4` + `dichvu`, và dùng `RIGHT(..., LENGTH(:key) + 1) = '_' || :key` khi đối soát `soctvpcl`.
- 🐛: Khắc phục 3 điểm tái kiểm toán N1, N2, N3 trên luồng thu/sửa/hủy viện phí gửi PACS.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1081
- 📗: Không thay đổi DDL. Mô tả: [Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md)
- 📕: Đảm bảo thu viện phí tại bệnh viện dùng `hdthudichvu = 1` hoặc `2` gửi PACS ngay khi thu đủ trên phiếu chính.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-publiccls-pacs-afterpayment-matrix.png)
🎬 **Video kiểm thử E2E trên phân hệ thật (9/9 trường hợp · 02:00 · 1600×900 HD):** [debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4)

## [v.3.26.1204.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp DLL: DH.PublicCLS, HosFees.DataAccess, OTH.Adapter] Cập nhật `Fees.exe` với toàn bộ bản sửa sau review YEUCAU #1081: bỏ cột `ghichu` không tồn tại trên `chidinhcls` & bổ sung chẩn đoán phụ/cờ cấp cứu/`ParaClinReqCode` chuẩn EMR khi gửi từ Fees; kiểm tra đủ điều kiện trên hóa đơn tách (`hdthudichvu != 0`) ở cả chiều gửi & hủy; hỗ trợ `soctvpcl` và lọc CĐHA/TDCN qua `dmloaicls`; loại bỏ race condition `CanLamSang.Delete`/`Update` legacy; truyền `CmdPgSQL.conn` cho luồng QR.
- 🐛: Khắc phục các điểm review C1–C4, H1, H3, H4, M1–M3, M5 của luồng gửi/hủy PACS sau thu viện phí.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1081
- 📗: Không thay đổi DDL. Mô tả: [Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md)
- 📕: Đảm bảo thu/sửa/hủy viện phí (bao gồm hóa đơn tách, phiếu chênh lệch `soctvpcl`, QR) gửi và hủy PACS chính xác, giữ nguyên các dịch vụ BHYT không chênh lệch còn điều kiện đã thu và bỏ qua dịch vụ `dath = 1`.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-publiccls-pacs-afterpayment-matrix.png)
🎬 **Video kiểm thử E2E trên phân hệ thật (9/9 trường hợp · 02:00 · 1600×900 HD):** [debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4)

## [v.3.26.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612040-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp DLL: `OTH.Entity`, `DH.PublicCLS`, `OTH.Adapter`, `HosFees.DataAccess`, `OTH.XForms.v.1.0`, `HosReg.Code`] Hỗ trợ đầy đủ chế độ tự động gửi / hủy chỉ định PACS sau khi thu viện phí (`ModernFramework` + `AfterPayment`): lưu thu mới (`LuuThem` & legacy `CanLamSang.Update*`), thu QR VietinBank/SHB (`paycenter.cs`), sửa phiếu thu có snapshot diff (`LuuChinh`), hủy phiếu thu theo phương án (a) (`XoaChungTu` / `DeleteNoi` — giữ lại dòng BHYT không chênh lệch nếu coi như đã thu, bỏ qua ca `dath = 1`), kèm 5 tùy chọn cấu hình mới trên `XFrmOptionPACS` và kiểm tra tổng chi phí/tạm ứng nội trú & BANT theo đợt.
- 🐛: Không tác động `Legacy`, `OnSaveOrder`, `ManualOnly`, form Ghi nợ và `FrmTamUng`; sửa lỗi race condition khi `chidinhcls.id = ''` và parse `current.system.luongtt` có dấu phẩy.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1081
- 📗: Không thay đổi DDL; lưu 5 option mới trong JSON `current.coderun` (`code = 'EOptionPACS'`). Mô tả: [Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md)
- 📕: Thu ngân thực hiện thu/sửa/hủy viện phí bình thường tại phân hệ `Fees`; lỗi kết nối PACS không làm rollback chứng từ thu tiền và được ghi log tại `current.pacs_message_log`.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-hospitaladmin-xfrmoptionpacs-afterpayment-enabled.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-publiccls-pacs-afterpayment-matrix.png)
🎬 **Video kiểm thử E2E trên phân hệ thật (9/9 trường hợp · 02:00 · 1600×900 HD):** [debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4)

## [v.3.26.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32612030-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosFees] Bổ sung tham số `tamungtuin_lienin` (`pLienIn`) cho Phiếu Tạm ứng tự in và bổ sung `pPhatSinh`, `pTamUng`, `pConDu` cho Phiếu Hoàn ứng tự in.
- 🐛: [HosFees] Khắc phục lỗi `kointructiep.TUvaHU = 1` bỏ qua `solientamung` khiến phiếu tạm ứng chỉ in 1 tờ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1079 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/473
- 📗: Đăng ký tham số `tamungtuin_lienin` trong `current.system` (module `5`).
- 📕: Xem chi tiết hướng dẫn thiết kế trang in và cấu hình tham số tại [Mo-ta-bo-sung-lien-in-tam-ung-va-cong-no-hoan-ung-issue-1079.md](../../Mo-ta-he-thong/FEES/Mo-ta-bo-sung-lien-in-tam-ung-va-cong-no-hoan-ung-issue-1079.md).
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1079/debug-image-fees-frmtamung-lienin-va-congno.jpg)

## [v.3.26.1130.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ cấu hình MisaWeb 3 tab (`Cấu hình kết nối`, `Viện phí`, `Nhà thuốc`) tách riêng Mã số thuế Nhà thuốc (`taxcode_nhathuoc`), chọn loại hóa đơn sử dụng (`HoaDonBanHang` / `MayTinhTien`) theo từng phân hệ và tự động truyền tham số `invoiceCalcu=true|false` khi Xem / Tải hóa đơn điện tử (`/invoice/Download`) từ Viện phí (`nhathuoc = 0`) hoặc Nhà thuốc (`nhathuoc = 1`).
- 🐛: Khắc phục tình trạng lỗi `InvoiceNotExist` / thiếu tham số `invoiceCalcu=true` khi xem hoặc tải hóa đơn điện tử Máy tính tiền (MTT) phát hành tại Nhà thuốc qua API MISA MeInvoice Web.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1056
- 📗: Cấu hình `OptionApiMisaWeb` lưu JSON trong `current.coderun` (`code = 'hddt_allhisoption'`); phân luồng hóa đơn theo `current.thuchi.nhathuoc` (`0`: Viện phí, `1`: Nhà thuốc). Tài liệu mô tả: [Mo-ta-Fees-MisaWeb-MST-rieng-nha-thuoc-hoa-don-MTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-Fees-MisaWeb-MST-rieng-nha-thuoc-hoa-don-MTT.md)
- 📕: Nhân viên thu ngân / quản trị cấu hình riêng MST và loại hóa đơn MTT cho Nhà thuốc trên `XFrmHisOption`; quá trình lập, xem, tải PDF/HTML hóa đơn Nhà thuốc tự động sử dụng đúng MST và tham số `invoiceCalcu=true`.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1056/debug-image-fees-xfrmhisoption-misaweb-ketnoi.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1056/debug-image-fees-xfrmhisoption-misaweb-vienphi.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1056/debug-image-fees-xfrmhisoption-misaweb-nhathuoc.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1056/debug-image-fees-frmmain-fullflow.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1056/debug-image-fees-xfrmvpnhathuoc-misaweb-mtt-thucte.jpg)

## [v.3.26.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611190-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosFees.BusinessLogic / HosFees] Bổ sung cơ chế làm sạch lý do thu viện phí và đồng bộ ký tự phân cách các loại chi phí thành dấu chấm phẩy (;).
- 🐛: [HosFees.BusinessLogic / HosFees] Sửa lỗi phần mềm lấy sai lý do thu bệnh nhân thu tiền vận chuyển khi chuyển từ bệnh nhân trước sang bệnh nhân BHYT chỉ trả tiền vận chuyển.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1101
- 📗: Không thay đổi cấu trúc bảng CSDL (sử dụng trường kho = 'CV' trong current.dmcls và current.chidinhcls).
- 📕: Menu Viện phí -> Thu phí nội trú / Thu phí ngoại trú: Lập chứng từ thu phí hiển thị đúng lý do thu của bệnh nhân, không còn bị ghép nối nội dung thu của bệnh nhân trước.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1101/debug-image-fees-cphibenhnhan-lydothu-vanchuyen.png)
![](https://i.vgy.me/tNLHsu.png)

## [v.3.26.1109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cập nhật DLL liên quan: HosFees (sửa lỗi NullReferenceException tại SetEmailTuDong khi lập phiếu thu bệnh án ngoại trú)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1082
- 📗: Bổ sung định nghĩa cột email trên layout NoiTru và dgChungTu
- 📕: Mở phân hệ Viện phí (Fees) -> Thu phí Bệnh án ngoại trú -> Chọn bệnh nhân BANT -> Bấm Lập phiếu thu
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1082/debug-image-fees-frmcphibenhnhan-bangoaitru-email.png)

## [v.3.26.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành lại Fees.exe theo bản cập nhật thư viện OTH.Adapter mới nhất (bổ sung key sync_misa).
- 🐛: Cập nhật thư viện dùng chung cho toàn hệ thống phần mềm DH-HIS.
- ☑: [YEUCAU Issue #1000](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1000)
- 📗: Cơ sở dữ liệu `nghia_vienydhdt` (Viện Y Dược Học Dân Tộc TP.HCM, mã CSKCB `79426`), bảng `current.coderun` (`code = 'MabvIsUsePrivateCodeBy'`).
- 📕: Thực hiện theo mô tả [Mo-ta-Medicine-Dong-bo-chung-tu-nhap-kho-Misa-Amis.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/Mo-ta-Medicine-Dong-bo-chung-tu-nhap-kho-Misa-Amis.md)

## [v.3.26.1103.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32611030-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosFees.BusinessLogic, HosFees] Đồng bộ logic khấu trừ tiền dịch vụ CLS thanh toán nguồn khác vào cùng chi trả và đồng chi trả CLS ngoại trú.
- 🐛: Sửa lỗi phân hệ Viện phí tính sai tiền bệnh nhân cùng chi trả đối với cận lâm sàng thanh toán nguồn khác (BV Cái Răng).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1075
- 📗: Cập nhật tính toán dựa trên các trường sdnguonkhac, psnguonkhac trong current.chidinhcls và lưu chính xác thucthubh, nguonkhac vào current.thuchi.
- 📕: Thu ngân thực hiện thu viện phí ngoại trú cho bệnh nhân BHYT có chỉ định CLS nguồn khác (như xét nghiệm tải lượng HIV HI07), phần mềm tự động trừ đúng tiền nguồn khác chi trả.
![Bằng chứng FrmCPhiBenhNhan CLS nguồn khác](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1075/debug-image-fees-cphibenhnhan-cls-nguonkhac.png)

## [v.3.26.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610160-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung trường thông tin Email và cơ chế tự động gán email trên các form thu tiền: FrmCPhiBenhNhan (Thu phí bệnh nhân), FrmCanLamSang (Thu Cận lâm sàng / Thu tự do), FrmChiTra (Thu tự do / Chi trả), và form lập hóa đơn tổng XFrmHoaDonTongTheoBN. Hỗ trợ tự động điền email từ phiếu thu gần nhất hoặc danh mục bệnh nhân và xuất hóa đơn điện tử.
- 🐛: Đồng bộ dữ liệu email khi lập hóa đơn điện tử cho các phiếu thu và hóa đơn tổng theo bệnh nhân.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/960
- 📗: current.thuchi (cột email), current.dmbenhnhan (cột email)
- 📕: Phân hệ Viện phí (Fees): Thu phí bệnh nhân (FrmCPhiBenhNhan), Thu CLS/Thu tự do (FrmCanLamSang), Chi trả/Thu tự do (FrmChiTra), Đồng bộ hóa đơn cuối ngày theo bệnh nhân (XFrmHoaDonTongTheoBN).
![](https://i.vgy.me/P2GFLd.png)
![](https://i.vgy.me/xrddoy.png)
![](https://i.vgy.me/h6CCY7.png)
![](https://i.vgy.me/xcAl7P.png)

## [v.3.26.1015.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610152-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Build lại Fees.exe đồng bộ với OTH.XForms.dll (v.1.26.1015.0) mới nhất trên dhlibraries; khắc phục tình trạng Fees.exe bị build trước OTH.XForms.dll trên CI Bot khiến form lập hóa đơn tổng theo bệnh nhân chưa nạp thay đổi mới (LOI #1042).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1042
- 📗: current.thuchi (cột masothue, tendonvibn, cccd, qhns, diachi, soctbltong)
- 📕: Phân hệ Fees - Menu Hóa đơn điện tử -> Đồng bộ hóa đơn cuối ngày - Theo bệnh nhân (XFrmHoaDonTongTheoBN) & Lập hóa đơn tổng hợp cuối ngày (XFrmHoaDonTong)

## [v.3.26.1015.1]()
- 🐛: Build lại Fees.exe đồng bộ với OTH.XForms.dll (v.1.26.1015.0) mới nhất trên dhlibraries; khắc phục tình trạng Fees.exe bị build trước OTH.XForms.dll trên CI Bot khiến form lập hóa đơn tổng theo bệnh nhân chưa nạp thay đổi mới (LOI #1042).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1042
- 📗: current.thuchi (cột masothue, tendonvibn, cccd, qhns, diachi, soctbltong)
- 📕: Phân hệ Fees - Menu Hóa đơn điện tử -> Đồng bộ hóa đơn cuối ngày - Theo bệnh nhân (XFrmHoaDonTongTheoBN) & Lập hóa đơn tổng hợp cuối ngày (XFrmHoaDonTong)

## [v.3.26.1015.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Sửa lỗi Fees không load đúng thông tin masothue, tendonvibn, cccd, qhns khi lập phiếu thu tổng theo bệnh nhân (XFrmHoaDonTongTheoBN) và hóa đơn tổng cuối ngày (XFrmHoaDonTong) (LOI #1042); bổ sung kiểm tra lệch thông tin, FormatRule tô màu và sort dòng lệch lên đầu, ComboBox chọn nhanh hoặc gõ trực tiếp trên dòng lệch; reset DataSource gridPhieuthuTH về null khi Bỏ qua; cấu hình hiển thị 23 cột chuẩn qua hàm dùng chung InitColumn. Cập nhật các DLL liên quan: OTH.Entity, OTH.XForms.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1042
- 📗: current.thuchi (cột masothue, tendonvibn, cccd, qhns, diachi, soctbltong)
- 📕: Phân hệ Fees - Menu Hóa đơn điện tử -> Đồng bộ hóa đơn cuối ngày - Theo bệnh nhân (XFrmHoaDonTongTheoBN) & Lập hóa đơn tổng hợp cuối ngày (XFrmHoaDonTong)
![](https://i.vgy.me/0Z0b3O.png)
![](https://i.vgy.me/iliom7.png)
![](https://i.vgy.me/jLkj6Z.png)

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610082-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phân hệ Viện phí (Fees): Chức năng Lập hóa đơn tổng (XFrmHoaDonTong) hỗ trợ thể hiện chi tiết nội dung từng dịch vụ CLS/Kỹ thuật khi phát hành HĐĐT MISA và bổ sung trường nhập Email khách hàng để MISA tự động gửi email hóa đơn.
- 🐛: Khắc phục lỗi hóa đơn tổng gửi sang MISA bị gộp 1 dòng duy nhất theo lý do thu; bổ sung lưu trường email cho hóa đơn tổng và tích hợp truyền sang API MISA.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/949
- 📗: Bổ sung trường email varchar(100) vào bảng current.thuchi; gom nhóm chi tiết từ các phiếu thu con qua bảng current.chidinhcls.
- 📕: Thu ngân có thể kiểm tra/nhập địa chỉ email trên form Lập hóa đơn tổng và phát hành HĐĐT MISA đầy đủ chi tiết dịch vụ CLS/kỹ thuật.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-949/debug-image-fees-xfrmhoadontong-misa-chitietcls.png)

## [v.3.26.1008.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610081-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Sửa lỗi tự động lấy số CCCD vào phiếu thu khi thu Dịch vụ, Thuốc NT, Lập phiếu, Phiếu thu NB, CLS không BHYT theo cấu hình V_TuDongLayCCCD
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1030
- 📗: Kiểm tra cấu hình tại bảng current.coderun (mã hddt_allhisoption), tham số V_TuDongLayCCCD = 1 và sudung = true
- 📕: Tại giao diện Thu chi phí bệnh nhân (HosFees.FormsV2.FrmCPhiBenhNhan), khi nhấn các nút thu (btnDichVu, btnThuocNT, btnLap, btnPhieuThuNB, btnCLSKhongBHYT), hệ thống tự động gán CCCD từ txtCMND_BN xuống txtCCCD_PT nếu cấu hình V_TuDongLayCCCD được bật, đồng bộ với hành vi của nút btnThem.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1030/debug-image-fees-cphibenhnhan-lay-cccd-dichvu.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1030/debug-image-fees-cphibenhnhan-lay-cccd-thuocnt.png)

## [v.3.26.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa toàn bộ các câu lệnh truy vấn nạp dữ liệu chi phí bệnh nhân, hóa đơn, bảng kê biên lai viện phí sử dụng OTH.Common.ClsSqlOidHelper.CastOid(...) và đồng bộ build Fees.exe phòng ngừa lỗi tràn số OID > 2.14 tỷ
- 🐛: Khắc phục triệt để lỗi OverflowException / ArgumentException khi load chi phí điều trị, hóa đơn viện phí và đồng bộ hóa đơn điện tử trên các cơ sở dữ liệu có OID vượt ngưỡng 2.14 tỷ
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/161
- 📗: Toàn bộ các bảng thuchi, hoadon, chungtu, bangke viện phí truy vấn cột oid được ép kiểu CAST(oid AS bigint) AS oid
- 📕: Phân hệ Viện phí (Fees) - Ứng dụng quản trị và thu chi viện phí bệnh viện. Chi tiết tài liệu: [Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md](../../Mo-ta-he-thong/PGDATABASE/Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-bang-ke-bien-lai.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-chi-tiet-hoa-don-thu-phi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-1.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktoncuoi-ton-cuoi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktrunglo-trung-lo.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmtkthekho-the-kho-duoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-secondstore-frmtkthekhotutruc-tu-truc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmcanlamsang-chi-dinh-cls.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmratoa-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frminphieukcb-kcb-ngoaitru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmketoa-ke-toa-tong-hop.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmphucvu-phuc-vu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmxacnhan-xac-nhan-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmmau192021-mau-21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu-vtyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-monitor-goi-so.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-frmbctonghop-ngoaitru-mau21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-xfrmbkxuatxml4750-thuoc-bhyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmdoituong.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmphankhu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-thtoant-du-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-chungtu-noi-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-cls-chidinhcls-xet-nghiem.png)

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Fees khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ tiêu đề DH.HIS Fees trên tab Form Home và thanh trạng thái chứa logoDH
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-fees-frmmain-home-dhhis.png)

## [v.3.26.1006.2]()
- ✨: Đồng bộ nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN=1: nạp thư viện LibraryApp mới, tự động đổi hình nền đăng nhập FrmDangNhap theo tông màu y tế background_dh, chuẩn hóa thanh trạng thái Status Bar 4 ô với biểu tượng logoDH và gán tiêu đề Form Home DH.HIS Fees.
- 🐛: Khắc phục lỗi kiểm tra kết nối ClsConnection.v_conn trong FrmDangNhap, đảm bảo phân hệ khởi chạy an toàn khi kiểm thử hoặc ngoại tuyến.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-46526 (hdhiswork/DUAN#34)
- 📗: Không thay đổi cấu trúc bảng hay dữ liệu PostgreSQL, cơ chế bản quyền chạy độc lập hoàn toàn với CSDL.
- 📕: Khi biến môi trường DHHIS_BANQUYEN=1:
  1. Giao diện đăng nhập FrmDangNhap chuyển sang hình nền nhận diện DH.HIS, loại bỏ thương hiệu cũ DHG Pharma.
  2. Tiêu đề Form Home chuyển thành DH.HIS Fees.
  3. Thanh trạng thái Status Bar chuẩn hóa 4 ô: Tháng làm việc: MM/YYYY | Tài khoản đăng nhập: Fullname | [logoDH] Bản quyền © 2020-2026 thuộc về DH | Phiên bản: <version>.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)

## [v.3.26.1006.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610061-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [HosFees.DataAccess] Sửa lỗi tính trùng tiền chênh lệch dịch vụ cận lâm sàng vào Biên lai khi chenhlech = 0 dẫn đến sai tổng phát sinh nợ và số tiền trả lại bệnh nhân tại phân hệ Viện phí (Fees)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1029
- 📕: [HosFees.DataAccess] Bổ sung điều kiện kiểm tra if (chenhlech == 0) return 0; tại các thuộc tính TotalThemCLS, TotalThemCLSChuaThu, TotalThemCLSDaThu trong class CanLamSangV2 (HosFees.DataAccess)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1029/debug-image-fees-thuphinoidru-govp-dungtien.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1029/debug-image-fees-thuphinoidru-tamminhduc-loi830.png)

## [v.3.26.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [HosFees.DataAccess] Sửa lỗi tính trùng tiền chênh lệch dịch vụ cận lâm sàng vào Biên lai khi chenhlech = 0 dẫn đến sai tổng phát sinh nợ và số tiền trả lại bệnh nhân tại phân hệ Viện phí (Fees)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1029
- 📕: [HosFees.DataAccess] Bổ sung điều kiện kiểm tra if (chenhlech == 0) return 0; tại các thuộc tính TotalThemCLS, TotalThemCLSChuaThu, TotalThemCLSDaThu trong class CanLamSangV2 (HosFees.DataAccess)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1029/debug-image-fees-thuphinoidru-govp-dungtien.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1029/debug-image-fees-thuphinoidru-tamminhduc-loi830.png)

## [v.3.26.1001.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32610010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cập nhật thư viện OTH.Entity.dll đồng bộ enum v_UseHddtBy.MisaWeb, khắc phục lỗi mất menu Hóa đơn điện tử (mnHddt) trên giao diện chính phân hệ Viện phí (Fees)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/880
- 📕: Cập nhật các DLL mới nhất (OTH.Entity, OTH.Adapter, OTH.XForms) hỗ trợ cấu hình và phát hành hóa đơn điện tử MISA Web OpenAPI
![](https://i.vgy.me/OZZ6Ws.jpg)

## [v.3.26.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ tích hợp Hóa đơn điện tử MISA meInvoice Web OpenAPI (Nghị định 123/TT 78) bao gồm các nghiệp vụ: lấy token xác thực, phát hành hóa đơn điện tử, thay thế hóa đơn, xóa hóa đơn (chuyển về 0 đồng) và tải hóa đơn bản PDF/XML.
- 🐛: Bổ sung nhận diện mã lỗi chi tiết từ MISA Web OpenAPI (InvoiceNotExist, DuplicateInvoiceRefID,...) và chuẩn hóa ký hiệu hóa đơn thay thế 6 ký tự.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/880
- 📗: Bổ sung cấu hình MisaWeb (urlPortal, appid, taxcode, username, password) vào trường hddt_allhisoption trong bảng current.coderun; lưu TransactionID vào cột current.thuchi.matracuu_hddt.
- 📕: Tại phân hệ Viện phí (Fees), người dùng cấu hình thông tin kết nối MISA Web OpenAPI trong Tùy chọn HIS; thực hiện phát hành HĐĐT tại FrmCPhiBenhNhan; thực hiện thay thế hóa đơn khi điều chỉnh thông tin/chi phí; xóa hóa đơn và tải hóa đơn xem trước/in ấn trực tiếp từ MISA Web.
![](https://i.vgy.me/OSXmmf.png)
![](https://i.vgy.me/MEAx3T.png)
![](https://i.vgy.me/8Gunhb.png)

## [v.3.26.0928.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Nâng cấp control chọn nhân viên dạng SearchLookUpEdit đa cột (tìm kiếm nhanh theo manv, họ tên, tài khoản) và hoàn thiện bộ lọc khi lấy lại dữ liệu
- 🐛: Khắc phục lỗi khuyết thông tin Họ tên, Ngày sinh, Địa chỉ của khách hàng xuất bán lẻ thuốc trên báo cáo giao dịch VietinBank
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/915
- 📗: Dùng SearchLookUpEdit với 3 cột (manv, hoten, taikhoan) có Find Box; lưu raw data và duy trì bộ lọc nhân viên khi loadData() hoặc đổi tab; truy vấn fallback khách hàng bán lẻ từ current.chungtu
- 📕: Tại form Quản trị giao dịch VietinBank, người dùng có thể tìm kiếm nhanh nhân viên theo mã hoặc tên trong danh sách lớn và lọc riêng các giao dịch của nhân viên đó khi xem, lấy lại dữ liệu hoặc in báo cáo giao dịch (XRptBCGiaodichThanhtoan)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-915/debug-image-fees-xfrmexchanges-danhsach-khachhang-banle.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-915/debug-image-fees-xfrmexchanges-loc-theo-nhanvien.png)

## [v.3.26.0925.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Fees Hỗ trợ chức năng Đồng bộ hóa đơn cuối ngày của Viettel thể hiện nội dung thu chi tiết (tách từng dòng dịch vụ CLS và thuốc khớp 100% số tiền thực thu).
- 🐛: Khắc phục lỗi ép kiểu Int32 trong LoadThuChi khi OID lớn hơn 2 tỷ và sửa lỗi fallback gom 1 dòng lý do thu khi đồng bộ hóa đơn Viettel cuối ngày.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/910
- 📗: current.thuchi, current.chidinhcls, current.pshdxn, current.dmcls, current.dmthuoc, current.coderun (hddt_allhisoption).
- 📕: Giao diện form XFrmSync (Menu mnViettelDongBoCuoiNgay trên FrmMain phân hệ Viện phí Fees). Sử dụng OTH.Adapter.ApiHddt.SetDetailInvoiceInfoByChitietClsThuoc + LoadInvoiItemVienPhi để tách chi tiết từng dòng CLS/thuốc.

## [v.3.26.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Fees Hỗ trợ chức năng Đồng bộ hóa đơn cuối ngày của Viettel thể hiện nội dung thu chi tiết (tách từng dòng dịch vụ CLS và thuốc khớp 100% số tiền thực thu).
- 🐛: Khắc phục lỗi ép kiểu Int32 trong LoadThuChi khi OID lớn hơn 2 tỷ và sửa lỗi fallback gom 1 dòng lý do thu khi đồng bộ hóa đơn Viettel cuối ngày.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/910
- 📗: current.thuchi, current.chidinhcls, current.pshdxn, current.dmcls, current.dmthuoc, current.coderun (hddt_allhisoption).
- 📕: Giao diện form XFrmSync (Menu mnViettelDongBoCuoiNgay trên FrmMain phân hệ Viện phí Fees).

## [v.3.26.0921.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609210-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms] Hỗ trợ thêm cột Địa chỉ bệnh nhân trên Form và khi xuất ra Excel của Báo cáo doanh thu PK 123 Hùng Vương trên 5 tab (Thuốc DV chưa VAT, Thuốc DV có VAT, Thuốc BHYT, CLS DV, CLS BHYT).
- 🐛:
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/921#issuecomment-36123 (hdhiswork/YEUCAU#921)
- 📗: Lấy thông tin địa chỉ từ trường `current.dmbenhnhan.diachi`.
- 📕: Mở phân hệ Viện phí -> Menu "Báo cáo doanh thu PK 123 Hùng Vương" (`mnChiTietDoanhThu_PK123_BK`), xem và xuất Excel dữ liệu có cột Địa chỉ bệnh nhân theo mô tả [Bổ sung cột địa chỉ bệnh nhân trên Form và xuất Excel Báo cáo doanh thu Phòng khám 123 Hùng Vương](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-Fees-Ho-tro-them-cot-dia-chi-bao-cao-doanh-thu-PK123.md)

![](https://images-worker.tlt25.workers.dev/i/01a0be85-a8cc-7ab4-8dbe-1cf847ce5447)
![](https://images-worker.tlt47.workers.dev/i/01a0be85-82fc-732c-8b76-9c4a7632d1b0)

## [v.3.26.0911.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp cấu hình BuildZip|AnyCPU (xuất bin\BuildZip) + Pre/PostBuildEvent gọi visualstudio-external-tool.js; nhận Resources/Roo.Exe.dll.zip đóng gói tự động khi build Roo.Exe
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📕: Updater Roo.Exe trong phân hệ luôn là bản mới nhất, thống nhất nguồn tải cập nhật remote/local
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt11.workers.dev/i/01a08e79-8ad8-7ce3-944c-604c313576cc)
![](https://images-worker.tlt10.workers.dev/i/01a08e79-d157-7b05-94ff-19611903d50b)
![](https://images-worker.tlt02.workers.dev/i/01a08f3b-912b-7723-8dc2-6350fb2e951c)

> ⚠️ **Lộ trình triển khai an toàn:** bản client cũ không biết CSDL remote (chỉ đọc `{DB}_app` local). Phải publish bản mới bằng **cách cũ** cho mọi trạm xong, rồi mới tạo/bật remote (`EOptionAdmin.Enabled = true`), sau đó mới publish tiếp lên remote. Không bật remote khi còn trạm cũ.

## [v.3.26.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609090-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng đồng bộ hóa đơn điện tử MISA.
1. Nguyên nhân: chức năng cấu hình `Làm trong tiền thuế đang là số âm`.
![](https://lh3.googleusercontent.com/pw/AP1GczNeOcwg3qeICXao5397uMDUUkO3WwcnVMtuGFUieEHJ6LXHQFXVmZLNTh4tgvv4bJLEUm0Roe2rgEvNf8PVIQI2z_O0fNyEY79MKMhOgKIm1_8R-qZ4Vfh2AxAzE1ypaeFuQzWnrsBMg5wYoIAq-H5I=w1296-h879-s-no-gm?authuser=0)
2. Cách khắc phục: điều chỉnh lại thông số cấu hình `Làm trong tiền thuế` về số dương và điều chỉnh code: nếu thông số cấu hình `Làm trong tiền thuế` là âm thì gán mặc định lại = 0.
![](https://lh3.googleusercontent.com/pw/AP1GczPO7bvxIkyjGGsAcio_hqnqs9DHiFlc6d36qoTgQ2lZVOz6D0px1ndGMNzSrI2xUgWvgBE1IUNn3cxgEQKUT75nT0fVv74Gxy6hbIVdprWtVRwwNk1Lsxap7YCZNjSHyGNUawwpyArwpb4FTAWdAtdF=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/995#issuecomment-35196 (hdhiswork/LOI#995)

## [v.3.26.0905.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609050-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees & HosFees] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMain_expb` (ngay đầu FrmMain_Load trước khi đăng nhập) và `ApplyChildForm` trong constructor của `FrmHome`, tự động đổi tiêu đề thành `DH.HIS Fees`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp trên ExplorerBar/Menu khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt03.workers.dev/i/01a06f09-a02b-7d73-a218-7dec72fae86f)

## [v.3.26.0904.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609042-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees & HosFees] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMain_expb` (ngay đầu FrmMain_Load trước khi đăng nhập) và `ApplyChildForm` trong constructor của `FrmHome`, tự động đổi tiêu đề thành `DH.HIS Fees`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp trên ExplorerBar/Menu khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt49.workers.dev/i/01a06c64-dac1-7f68-9176-ce5e0d13b1c3)

## [v.3.26.0904.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees & HosFees] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMain_expb` (ngay đầu FrmMain_Load trước khi đăng nhập) và `ApplyChildForm` trong constructor của `FrmHome`, tự động đổi tiêu đề thành `DH.HIS Fees`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp trên ExplorerBar/Menu khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt49.workers.dev/i/01a06c64-dac1-7f68-9176-ce5e0d13b1c3)

## [v.3.26.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32609040-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Fees & OTH.PAY.ViettinBank.Admin] Bổ sung phương thức FillUserInFromChungTu trong XFrmExchanges tự động tra cứu bù thông tin người in/lập chứng từ (userin) từ bảng current.chungtu / current.pshdxn cho các giao dịch thanh toán xuất bán lẻ quầy thuốc có cột taikhoan rỗng khi tải dữ liệu đối soát tab "Thanh toán" (pageYeuCauThanhToan) và tab "Tổng hợp theo bệnh nhân" (pageTonghopBN).
- 🐛: [Fees & OTH.PAY.ViettinBank.Admin] Khắc phục tình trạng thiếu thông tin "Tài khoản" và sai nhóm "Người thực hiện" khi xem Báo cáo giao dịch Viettinbank.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/908
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/19
- 📗: Tra cứu current.chungtu và current.pshdxn theo transactionid / patientid để map userin vào bảng kê giao dịch exchanges.
- 📕: Vào Phân hệ Fees -> Bảng kê -> Thanh toán không tiền mặt -> Viettinbank - Báo cáo giao dịch: tab Thanh toán và Tổng hợp theo BN tự động hiển thị đầy đủ thông tin Tài khoản và gom nhóm Người thực hiện chính xác theo nhân viên xuất bán lẻ.
- Thực hiện theo mô tả [BỔ SUNG THÔNG TIN TÀI KHOẢN VÀ BẢO LƯU NGƯỜI IN KHI THỐNG KÊ THANH TOÁN QRCODE NHÀ THUỐC](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Hau-mo-ta-bo-sung-thong-tin-tai-khoan-khi-thong-ke-thanh-toan-qrcode.md)
  ![](https://images-worker.tlt24.workers.dev/i/01a06b3c-cdf4-760a-884f-95e21afdc257)

## [v.3.26.0817.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608170-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng thu tiền ngoại trú lỗi thu sai tiền bệnh nhân.
![](https://lh3.googleusercontent.com/pw/AP1GczOgWvl1pBV5fFXjGFy-pdXZuPB9bqL43j0nfYWZsgmn-nO3ihvMBJtxWat1lJVbi_kGaXHYeVLA1PmP4qr0JiJ2kPqs7uYwjl1XpsI2flHn9HNMBAgWuR4UwWNi0xrHnvr9YowbpWJgpu6AzkKig1rv=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/969#issuecomment-32936 (hdhiswork/LOI#969)

## [v.3.26.0813.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees: Phiếu thu chưa hiển thị đầy đủ tên thuốc
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/955
- 📕: Fix lấy tên đầy đủ không tự động xoá ký tự % khi dùng hàm chuyển Entity

![](https://i.vgy.me/0ANYUN.png)

## [v.3.26.0811.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32608110-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi thu tiền bệnh nhân nội trú BHYT.
![](https://lh3.googleusercontent.com/pw/AP1GczNyHG4DFHrWDruVF51jWtQsYadJV4Hhl3WUEbdgB9pM3Y3__EB0JsDaO0HhOYeUz2eZd4ax5WPgDyqHcoxsF6Im_lRnutMY5Hmaec9eWrYYp0wvDW0I3lR1Xf3FzGgqfct4UjsPMkBjecXnzIuUgNWv=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMz425gzu7v7pwul5uUZuRx3O_rviFAWYPgHSod3d1SqwLpmQv2hV4i2yZl0qsQPH64-pvr6NrEJCblW_krxGi-PKBQ1qy3-4oh52A0SepYSBf7u7XiF_r7k3PICxAmVXJwRGJdaMeKgTlNhU2KASHA=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/962#issuecomment-31871

## [v.3.26.0724.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi:
1. Bệnh nhân đã thực hiện thu tiền vẫn hiển thị chi phí chưa thu và tiền Người bệnh trả. Lưu ý: do chức năng lập phiếu thu dịch vụ phiên bản cũ lỗi, nên để đúng thì xóa phiếu thu dịch vụ rồi lập lại phiếu thu dịch vụ mới.
![](https://lh3.googleusercontent.com/pw/AP1GczOVAq_TiJmCl_3T_pdnP1VtfxouX-n7fBoIUeKAohiXIbmTe7Zq30rH0g-l_2akO7E-h-O3ukwOIDtALyKeJEOELT83rITDVmY2XF_f_EUFgpK7RQLIC69_Uc8sDULa7yGRzCHCnwE0-VMXLm8bGssO=w1654-h879-s-no-gm?authuser=0)
2. Chức năng thu tiền nhà thuốc.
![](https://lh3.googleusercontent.com/pw/AP1GczN-xsz5QelpTl3aDic_5MtU3xyA9ung7uaJQM_8F2LsIFf-1VKxnV5Q0K_Ah9deGhSDuga6D5vkTpzM-SbuEghaL7PJgdWPS98TQZ4aJERUJO7qS0FH9H1xP94WT36xVXNG17nnq-Ft-zOl5w_Y3EyA=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/918#issuecomment-31285
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31341
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31362

## [v.3.26.0723.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607231-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tính chi phí người bệnh bệnh án ngoại trú theo mô tả: [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md)
![](https://lh3.googleusercontent.com/pw/AP1GczPzWJsnxrcchNA48CrJy13sW3drug4t0VxPWbYe4NnI8sGYr_AWONvB5k5Z6Uu6-EpuzVLOiyNF4_Kz0F2wL9RbJdrcTUQkoqjfM3Ewbo41fmOhVBBdLQRd0tZnLfHEW5odW-8xPqBqAG84-stpUaLc=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31238

## [v.3.26.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607230-NasDHSolutions.json)</sup></sup></sub>
- ✨: cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨: **_Bổ sung key theo Hợp đồng: `74167`._**
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0722.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607220-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi phát sinh thu người bệnh nội trú.
![](https://lh3.googleusercontent.com/pw/AP1GczMIe1Bwyf62egkEBjn6B-iQPV8dUQNA0xOw75NowiFtwB-qyr7Wd2waVKzdIknHJ12YL2Lyo928pmDd3-afDMHi1Tuf8e6KteGb9E9sQKQ-pA01OZSHrUggqEGFCfO7ihva31sxbOI7toKU06yYKEzG=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/918#issuecomment-31160

## [v.3.26.0720.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607201-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi thiếu tiền thuế cho phiếu thu viện phí, thu tự do HDDT VNPT
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/149

![](https://i.vgy.me/qthMjL.png)

## [v.3.26.0720.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi khi cấu hình option thuế xuất cho viện phí và phiếu thu tự do không tính được thành tiền trước thuế theo thuế xuất được cấu hình HDDT VNPT
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/149

![](https://i.vgy.me/Q5zqEU.png)

## [v.3.26.0717.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees: Không gửi được thành tiền trước thuế <Total> lên HĐĐT VNPT
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/149
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/MO_TA_LOI_KHONG_GUI_DUOC_TOTAL_HDDT_VNPT.md

![](https://i.vgy.me/QpZQ3n.png)

## [v.3.26.0715.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607151-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi bệnh nhân nội trú sai tổng tiền phát sinh.
![](https://lh3.googleusercontent.com/pw/AP1GczNAL7BgztrzskxCZsYIvIsP3IP62UsRb0y11R9by15GbfCjqoa--o5fzlM1vDLefqjO2uYCKHqZF6BDZAVeZ6a05ksJ5WMGW5dcUf0WS3tZLUfGlUfxxIXFpsuQAIJlY2o13bTR5GC5oR2WP0cZTntK=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/918#issuecomment-30707

## [v.3.26.0715.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees: Không gửi được thành tiền trước thuế <Total> lên HĐĐT VNPT
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/149
- 📕: Xử lý lại Product.Total và GrossValue có cộng thêm các chi phí không chịu thuế VATRate = -1 HDDT VNPT

![](https://i.vgy.me/CG5w4r.png)

## [v.3.26.0710.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607100-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi load danh sách bệnh nhân khi cấu hình máy check thu tiền nhà thuốc.
![](https://lh3.googleusercontent.com/pw/AP1GczMPB7uW8PCXqF0uXiG0iNkCbaTjqPf7svcLTpo6GHn7jZB2DWV4OmjpUly1MXjZvFFz8z9Bby_kyKnvEQPwsnXfTzdPyPn5Hi_TLbcqZQB97aMHdR_spI3mZwJmJ1KIdvSGF9fVaQU3SYSU2tpQvr-c=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30625

## [v.3.26.0709.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32607090-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng thu phí người bệnh trái tuyến theo Nghị định 188/2025/NĐ-CP và theo mô tả [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOz9cfSLJrg3JaDNl30EWtL8dIYBGvki2rfKqHoDYB0Rcfrj3HqpPbr8xUfi00jDQXNzI_aAzQXQO5RzZks-iHP2eVZaai77aP-Jtj4lYwwzc8ITBIk6fqnCqAOsw8oVXsBFAUgFCIrEiuPttEObE7B=w1661-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNuGiyxe2Dl1rO6czmOPyz1XSnSMpo-MNCw_fuQozMZ4o9TTqMq6N5VQZxKk8h-I7-i_Jz9KsFMVTILpuoAaq8uJf6-elSUnQC0DpPioF_A1Mf6VAFLdtJSz-7gVRvxDswqRMZucmfNHQ--KXx9GeHK=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30246

## [v.3.26.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees Tích hợp Đồng bộ Hóa đơn điện tử với VAT Theo cách mới
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/750
- 📕: Demo HDDT VAT theo M-Invoice

![](https://i.vgy.me/MoFT1E.png	)

- Thêm mới

![](https://i.vgy.me/lZUiaH.png)

- Thay thế

![](https://i.vgy.me/AvUuH7.png)

## [v.3.26.0514.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605140-NasDHSolutions.json)</sup></sup></sub>
- ✨: TK - Hóa đơn điện tử Misa (Nhà thuốc) - PK Bình An
- ✨: Yêu cầu - VATRateName trong chi tiết hoá đơn nhà thuốc giá trị NULL khi lập hoá đơn nhà thuốc HDDT MISA
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/87
- 📕: Bổ sung option thay thế giá trị = null cho hoá đơn nhà thuốc nếu VATRateName = 0%

![](https://i.vgy.me/t0PhBP.png)
![](https://i.vgy.me/6fFGED.png)

## [v.3.26.0507.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605070-NasDHSolutions.json)</sup></sup></sub>


- 🐛: Sửa lỗi tính sai tiền chênh lệnh cận lâm sàng.
![](https://lh3.googleusercontent.com/pw/AP1GczNmZGHjA8FRgQmQx6q4dZxyGjMQ4tq5O-jWl4lIxLUN8RH-q_G8lpi4ujOBwalJrgguTBSih_TMdJIJ8ZPXGEs6HOJLnCieOFvzjw6f0og7KXZYdMqGoNdkh0dAbRr1G2Gu3GyOtZszb2mNJ7vKVj7K=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/830#issuecomment-27061

## [v.3.26.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32605050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Form lịch sử đồng bộ HDDT hiển thị mất ký tự % chuỗi json
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/87

![](https://i.vgy.me/MkVa1h.png)

## [v.3.26.0423.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees: Bổ sung cấu hình HDDT nhà thuốc khi kết nối với MISA

- ☑: https://i.vgy.me/DXDJxy.png

- 📕: Thử lại phát sinh lỗi khi lập HDDT MISA

![](https://lh3.googleusercontent.com/pw/AP1GczM51jYhOGiqsbfInd3Z1IoU7ofO-ZX5gwG4z1XXj5oa5Gft_itd-RNPUFcXV7EOLwnPJravWNszzyMF0ToYSVbvm6E_iiw7uVdP3IOd-7wgAqEB9cWe18pBjcsm96KwpJ49fhH1dgkkyyFT6FU_0X5x=w1698-h911-s-no-gm?authuser=0)

- 📕: Thêm trường IsTaxReduction43 cho HDDT MISA

![](https://i.vgy.me/DXDJxy.png)

## [v.3.26.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees: Bổ sung cấu hình HDDT nhà thuốc khi kết nối với MISA
- ☑: https://i.vgy.me/DXDJxy.png

- 📕: Thử lại phát sinh lỗi khi lập HDDT MISA

![](https://lh3.googleusercontent.com/pw/AP1GczM51jYhOGiqsbfInd3Z1IoU7ofO-ZX5gwG4z1XXj5oa5Gft_itd-RNPUFcXV7EOLwnPJravWNszzyMF0ToYSVbvm6E_iiw7uVdP3IOd-7wgAqEB9cWe18pBjcsm96KwpJ49fhH1dgkkyyFT6FU_0X5x=w1698-h911-s-no-gm?authuser=0)

- 📕: Thêm trường IsTaxReduction43 cho HDDT MISA

![](https://i.vgy.me/DXDJxy.png)

## [v.3.26.0422.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604221-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tổng phát sinh trên Form vẫn chưa khớp.
![](https://lh3.googleusercontent.com/pw/AP1GczMIT1eXWYV9vN3kYyKDYkKr-1h6n2MPpgOhcjP-xHiYQUuQS5dYBn-l_gYMLuCvlKoU0RRYAGsVxaivztVBgldJA6CjUV0q0F-HCS0VKpwUvFZHBt14uh0UwGKD8l0VMh-fxZRzrBLa7UGdmEf_UNeY=w1654-h879-s-no-gm?authuser=0)
https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees: Bổ sung cấu hình HDDT nhà thuốc khi kết nối với MISA
- 🐛: Fix để trống giá trị trường OrgInvDate nếu không phải gọi thay thế HDDT MISA
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/703
- 📕: Thay đổi kiểu dữ kiệu trường OrgInvDate để bỏ trống giá trị nếu không phải gọi thay thế HDDT MISA

- Lập

![](https://i.vgy.me/RHN4MR.png)

- Thay thế

![](https://i.vgy.me/ygnIgg.png)

- Xoá

![](https://i.vgy.me/PsAm5t.png)

---

- 🐛: Lỗi - Fees: Phiếu thu BA ngoại trú chưa load thông tin CCCD
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/820

- 📕: Nguyên nhân lỗi : ngoại trú, nội trú và BANT load thông tin riêng nhưng đối với BANT vẫn chưa lấy thông tin dmbenhnhan.cmnd
- 📕: Xử lý : lấy thêm thông tin dmbenhnhan.cmnd cho BANT

![](https://i.vgy.me/Z6GKaR.png)

## [v.3.26.0421.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604210-NasDHSolutions.json)</sup></sup></sub>


- 🐛: Sai tiền tổng tiền phát sinh.
![](https://lh3.googleusercontent.com/pw/AP1GczNKjBiT64Z92OhTQId5xYGAW9rsxvctSYjnMNu2qIWiEt0QGbtD6wTNRZ-ve9kYr98tsWBX8hZjOyWKMVDMwIRpZR3bjBh5-Cdu1K0huIo6FAqMi6TcHXYWiECy6qnKMaabXxXI5NGf7vnmZf5ikBqZ=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-26379

## [v.3.26.0417.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604170-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOm11E8HFsZg17OVsSh1UynM9UjTjvMPRf9DtpTn_PxrF85YrmKtj-NS7W6dZfYeKOJWD7PmrtxxujDbU1lJOynQhLrPimER_x00grWrTpbvyDG5Scw7RCn7hNSTIn1PhihwEjTLFmnGIxl-iLKuPsM=w1654-h879-s-no-gm?authuser=0)
https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0416.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604160-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOGSEEd85eAui3Vr2iCdzGTqiaeo5jotwYeibxWxTLRFLU828r4o6KbxjlB99tT7uZEwVWnJcuP2Q6erJ3EqEyWRxp-SiKFkRk4GwyDtfuPv_o1jK_qMIPkFHZOnMN8uSVyk9EoAihpsUYoor5NK-8z=w1287-h870-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOn6UQC8nYJl7PDdtN2n9UGhDwosuK2hQAu7v9Ioz95-h3Wm1cAMTf9FwbFNUPNf9S7UedCtnDVhyuHHClNkXA8L0IzTuTI-X76oEG0DPCyIJgyMCaZr8du5hRqGFo-89CO6tkfQtDphVAvqpU8a0Ya=w1658-h879-s-no-gm?authuser=0)
https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0415.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32604150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOZFadisqU1jXB6EK-Y5Dc5RHpTqVNN_01CX25gQtqMRqSRKi3wbbmYraSsoFPA1mpB872gcIpXGrnQhlt3FLp2pJMqlY-48gNhwBHncp0DZUkhPppZC0fZamrJV_HRDUeFLZhc7734G1h47Wdk9Qsy=w1658-h879-s-no-gm?authuser=0)
https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0331.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603310-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - FEES - Đồng bộ Misa Toa thuốc BANT không đồng bộ
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/800

![](https://files.catbox.moe/7bnuue.png)

## [v.3.26.0330.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees: Bổ sung cấu hình HDDT nhà thuốc khi kết nối với MISA
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/703
- 📕: Design lại giao diện cấu hình HDDT MISA tách tab riêng.

![](https://files.catbox.moe/puyo4b.png)

![](https://files.catbox.moe/kmokpv.png)

- 🐛: Lỗi - Không hiển thị được nội dung thiết kế mẫu Bảng kê QR
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/799

- Fix mất nút trạng thái QR Viettin ở màn hình độ phân giải thấp

![](https://files.catbox.moe/1gkczr.png)

- Fix không load được trang in mặc định, design trang in trong báo cáo Bảng kê QR

![](https://files.catbox.moe/s55ibj.png)

![](https://files.catbox.moe/rh063e.png)

## [v.3.26.0327.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees: Bổ sung cấu hình HDDT nhà thuốc khi kết nối với MISA
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/703

- 📕: Mô tả : https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_CAU_HINH_NHA_THUOC%20_RIENG_HDDT_MISA.md

![](https://files.catbox.moe/la0m54.png)

![](https://files.catbox.moe/by9a80.png)

![](https://files.catbox.moe/rxvsjd.png)

## [v.3.26.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi không lưu được thông tin khi chỉnh phiếu thu khác thangkt
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/698

![](https://files.catbox.moe/5xarn9.png)

## [v.3.26.0306.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn điện tử Softdream
- 🐛: Fix lỗi không cập nhật được thông tin phiếu thu khi chỉnh phiếu thu khác tháng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/698

![](https://i.vgy.me/VtoWkh.png)

## [v.3.26.0306.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn điện tử Softdream
- 🐛: Fix lỗi không cập nhật được thông tin phiếu thu khi chỉnh phiếu thu khác tháng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/698

![](https://i.vgy.me/VtoWkh.png)

## [v.3.26.0305.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn điện tử Softdream
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/698

- Bổ sung nghiệp vụ thay thế hoá đơn khi chỉnh chứng từ, thay thế 0 đồng khi xoá chứng từ

![](https://i.vgy.me/ZOjgCr.png)
![](https://i.vgy.me/YHVfdT.png)

## [v.3.26.0304.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32603040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn điện tử Softdream
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/698

- 📗: Mô tả : https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_THONG_TIN_CCCD_VA_QHNS_CHO_HDDT_SOFTDREAM.md


![](https://i.vgy.me/6yO6Ey.png)

![](https://i.vgy.me/dZdsDU.png)

![](https://i.vgy.me/KVj0OB.png)

## [v.3.26.0223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32602230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32602230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32602230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Fees: Bổ sung mã tra cứu hóa đơn vào phiếu thu
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/676

![](https://i.vgy.me/EjS4fj.png)

![](https://i.vgy.me/Cv6qmd.png)

## [v.3.26.0212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32602120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32602120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32602120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Fees: Bổ sung mã tra cứu hóa đơn vào phiếu thu
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/676

![](https://i.vgy.me/EjS4fj.png)
![](https://i.vgy.me/Cv6qmd.png)
![](https://i.vgy.me/lVhG1f.png)

## [v.3.26.0123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees: - Bổ sung thành tiền trước thuế khi Lập HDDT VNPT - YEUCAU - dh-issue- #623
- ✨:  ***Điều chỉnh HDDT.VNPT giá trị các GrossValue lấy theo thành tiền trước thuế (product.Total)***
- ![](https://images-worker.tlt19.workers.dev/i/019be8b8-6f19-72e4-a669-31f9df5ea5df)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/623

## [v.3.26.0122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601220-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees: - Bổ sung thành tiền trước thuế khi Lập HDDT VNPT - YEUCAU - dh-issue- #623
- ✨:  ***Tính lại tiền thuế đối với MTT (VNPT).  Amount: tiền sau thuế (bằng với số tiền thu ở Fees) trong chi tiết và hóa đơn, Total sẽ tính lại theo phần trăm thuế VAT theo cấu hình.***![](https://images-worker.tlt49.workers.dev/i/019be4de-fab1-7e8b-af65-cdf8180ec1ed)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/623

## [v.3.26.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601130-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees: - Bổ sung thành tiền trước thuế khi Lập HDDT VNPT - YEUCAU - dh-issue- #623
- ✨:  ***Chỉnh Product.Amout (Tiền trước thuế). Invoice.Total (Tổng tiền trước thuế). invoice.VATAmount (Tổng tiền thuế). invoice.GrossValue (Tổng tiền trước thuế theo thuế suất)***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/623

## [v.3.26.0112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees Báo cáo biên lai không lấy được địa chỉ bệnh nhân xuất bán lẻ (BV Ô Môn)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/685

![](https://files.catbox.moe/9aidie.png)

![](https://files.catbox.moe/a5h999.png)

![](https://files.catbox.moe/2d6i7p.gif)

- Giới hạn khi tạo quyển BL

![](https://files.catbox.moe/hn2puh.png)

## [v.3.26.0106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601061-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees: - Bổ sung thành tiền trước thuế khi Lập HDDT VNPT - YEUCAU - dh-issue- #623
- ✨:  ***Bổ sung HDDT VNPT các thông tin thêm (<Product>.VATRate
VATAmount), Tính lại trong <Invoice>.VATAmount bằng tổng chi tiết trong <Product>***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/623

## [v.3.26.0106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32601060-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees Chức năng thu tiền ngoại trú Thuốc NT (BV Ô Môn) - LOI - dh-issue- #682
- 🐛:  ***Chỉnh lỗi phát sinh khi thu tiền Nhà thuốc.*** ![](https://images-worker.tlt39.workers.dev/i/019b925f-4e29-7b89-87a3-9967af64f630)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/682

## [v.3.25.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512220-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Fees Báo cáo bảng kê bệnh nhân nợ viện phí - BN Nội trú

1. Bảng kê/ nội trú/ Bệnh nhân nợ viện phí
![](https://lh3.googleusercontent.com/pw/AP1GczMUVCCBlzwhdD8kd_2rWtCJ0rEgXhsFBDu31eOeZK8FDs8rZCilTdscX4MZbxK3EH0vVDyeYikIp18mp7CHYks65cxPxa92r50C2mcDwGy9-TLzIi3sEqmaaHjU7ZSCfYbKx-F1R-ZblTfG9kZUhxOU=w1658-h879-s-no-gm?authuser=0)

2. Bảng kê/ ngoại trú/ Bảng kê chi tiết theo bệnh nhân - Ngoại trú
![](https://lh3.googleusercontent.com/pw/AP1GczOKIyuBogNHDuismaSc3-CFdmFReASIAtcEePBW7AwnnX008WM2QtLkUhbURr23iq09pyGaLdYHGRa2xBhteWGxduGyHsPnBtw4FBO2o3Dy8ch1kMaBhoGmsxoO69utDIUZ1Tq-17FvI2MPj6Hc9_15=w1658-h879-s-no-gm?authuser=0)

3. Bảng kê/ Tổng hợp/ chi tiết theo bệnh nhân
![](https://lh3.googleusercontent.com/pw/AP1GczOFupZSZKuD_YK9y4qI-SisiElVCIVCD2svK4ia1F-Q7nrna94EtBAzSFTouJBiBz2FQxuiUCF-l1bVVoIOx4s3-6Vsn2l4QbzPNkdsPsm2in0DMQXx0vycBBBF7C6OSvcOj1hRDELxZytvTdWLNtC2=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/669

## [v.3.25.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512180-NasDHSolutions.json)</sup></sup></sub>
- ✨: LỖI - Chi phí nguồn khác không check thanh BHYT trong danh mục bảng kê 6556 không thể hiện tiền qua cột khác
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/77
- 📕: Thêm option để thu chi phí thuốc và CLS thuộc nguồn khác không thanh BHYT

![](https://i.vgy.me/zDPv4g.png)

- Không thu
![](https://i.vgy.me/WqImSf.png)

- Thu
![](https://i.vgy.me/ImYoAX.png)

## [v.3.25.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix thiếu làm tròn số theo option đã cấu hình khi lập HDDT Viettel
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/642

![](https://i.vgy.me/ZJh4aG.png)

## [v.3.25.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix gửi sai chi phí khi đồng bộ MISA đối với trường hợp tổng tiền BH bằng với tiền thu
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/90
- 📕: Điều chỉnh lại điều kiện tổng tiền BH >= tiền thu thì tính phần trăm thu

![](https://files.catbox.moe/48dm6b.png)
![](https://files.catbox.moe/4qhi4w.png)

## [v.3.25.1210.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512102-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512102-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512102-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md).
Bảng kê chi tiết theo bệnh nhân:
![](https://lh3.googleusercontent.com/pw/AP1GczOJUDqrExORPz8u7aC7RMYB6WSnpEhNJccQ_RoanvcCtOsuMcgcma7ppZxTBfzAnYULp2H0Baxno8LNaLtMmVa7n8LEqkPSNBE1dyQAf2mlVUF-JtJtA1CwI-LIl4SgYSOR2wiIF6mehixANr4RqEPO=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNJuP0FRx8jzMNVIfkPsYLkZZeo9cSjMXwr44hlfc_JeNvmtv-0UJg3VMKHsDnC0PzaFAHR3EO6VE4jGe9Pi37fvqgBCMfHYRNfO9a9t-B_Vwe1rE0K-OdJ1Dkn7Fw7_n-xwSB5azBzqSrP_8K9aaVM=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1210.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512101-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Đồng bộ hoá đơn MISA AMIS không tham chiếu được phiếu xuất kho độc lập
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/90
- 📕: Bổ sung thông tin lý do thu lên form danh sách đồng bộ MISA

![](https://files.catbox.moe/3osa9u.png)

## [v.3.25.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Đồng bộ hoá đơn MISA AMIS không tham chiếu được phiếu xuất kho độc lập
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/90

![](https://files.catbox.moe/saxcvs.png)

## [v.3.25.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512090-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md). Gồm:
1. Bảng kê => Tổng hợp => Chi tiết - Theo bệnh nhân
2. Bảng kê => Nội trú => Chi tiết - Theo bệnh nhân
3. Bảng kê => Nội trú => Theo dõi chi phí điều trị
4. Bảng kê => Nội trú => Tổng hợp - Theo dịch vụ
5. Bảng kê => Nội trú => Chi tiết - Theo dịch vụ
6. Bảng kê => Tổng hợp => Tổng hợp - Theo dịch vụ
7. Bảng kê => Tổng hợp => Chi tiết - Theo dịch vụ

![](https://lh3.googleusercontent.com/pw/AP1GczMIdEX103xUVBKLPEhjzcgP1VKXpnNdDi_wgU3pYb5JfP7Wk6GGArWy-Tcc7RNvcc1Gx94H2x7oNYTVo_6dP7WItfqVmKrObI7GPi7leGXZxWRIj-OcJov70PE7CEo052daVWSXWs-UOd_Tfk6PEEmc=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczONZPtCOEHMSYIptox2b2cikmrUf0n98LRQfsJZCBLyfP1c75JkFdgWctHoWDZzASU7BjQMzFUmhFtYFmAXgCCEK9Q4DiuBObgsjtJYlBvJ5Udrve7ssV4W-CX0EIDWDVU0sah-eyiY7HdmmAQJBxT0=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOnxa1GlqaAzvnkvbR_ilze95JJztHBKpHQniXWM012hnrnG2LEWs5vrMi9Ah7vryeqAfChwtwx4RaAmuVV8RconwVTHg_svPVygWRmQkSTsbmv3GQwdP020qPEaOtpHkuv4oXOihuXI-kWoip3kozR=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPGlTfVMB-1hld_jFXSOER-DsgQzDSVTCLWjRbNM-QQLgm0w6ldmUWTLLyKRbXUkI7aFcQ6JY97i1qvPZH5to3x-O3s6rPVOzgjAm5qNjdv94rJswuClRBgNW3XYMS5YY4SkBTb2P6XzROatR6UPafK=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOVOaPrGfaCUQiJTw8o-zDHiHV6zo727Osx6xkKvNESxQX8lcrEnt0MtxraBE6RblkhCuUi-j8O1HJiU8RVg_5c84lIIggtfUmBN5PTM8dAqGPEXiX6c0B52JRUDIkWDITIOkSxe3pcAa2ctARN9u6D=w1663-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNvikCp8qi9LEUVoWHh0o52EYmeF4R-o8i5-iqDy9n9hxgtUI1E1ezVN-O-xaQ4P1qXXjNhEl0EMdPIj4Adx0SMcslNsYcN11EbwtqQO3x_DSG9GD-BfqqU3Y7p0zGoSM3V5PGMT5mmm6PpNzqq8zcd=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMjOnQwPNY6cDToHFwa0lYPTRrQUxFOxUAG2oVjjMrL_OLs0IIwiGczQX4FCFb6bMqHz5xOSwiWTZEDzz1C3Panh6EMXiQMt5H-vqHGIT1WmoXeMh_9Jk2Gj5Xx9hd4IcqXnxO3pl2SQlMLmm62mSOV=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512080-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees chức năng xuất Excel báo cáo Theo dõi chi phí điều trị bệnh nhân Nội trú (BV Thốt Nốt) - LOI - dh-issue- #652
- 🐛:  ***Chỉnh chức năng xuất Excel bằng button , và xuất trên lưới (xuất không có dữ liệu).***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-19h09p00.884.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-FreeCommander-2025-12-08-19h20p07.375.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/652#issuecomment-19954

## [v.3.25.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512040-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOBAoGD6ryWfFZXnw9EG10jC2_xQWJzDoz6K2W6eNviYJAsfBAn81JQ-He_su7qoXAjF7SzJkZfQGyrvl1bh7-aQKb_IibrTGArkUgmIkeKrScNAhQXeyFadQQlqK3eMF_8jfP24dq44v0Z4Dy75-el=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1203.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512033-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512033-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512033-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cập nhật thiếu giá trị thuchi.thucthu_thuong khi chỉnh phiếu thu tự do gây ra lỗi không đúng thành tiền khi thay thế HDDT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/642

![](https://files.catbox.moe/9s73yh.gif)

## [v.3.25.1203.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512032-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không thông báo xác nhận thay thế HDDT khi chỉnh phiếu thu tại Form thu tự do
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/638
- 📕: Bổ sung thông báo và xác nhận thay thế HDDT khi chỉnh phiếu thu

![](https://files.catbox.moe/usrh84.gif)

## [v.3.25.1203.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512031-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không thay thế hoá đơn khi thao tác chỉnh phiếu thu đã lập HDDT tại Form thu tự do
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/638

![](https://files.catbox.moe/zapix1.gif)

## [v.3.25.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không thay thế hoá đơn khi thao tác chỉnh phiếu thu đã lập HDDT tại Form thu tự do
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/638

![](https://files.catbox.moe/zapix1.gif)

## [v.3.25.1202.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512022-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512022-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512022-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Thay thế hóa đơn 0đ không xóa được phiếu thu.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/638

![](https://files.catbox.moe/u8u9xd.gif)

## [v.3.25.1202.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512021-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md).
![](https://lh3.googleusercontent.com/pw/AP1GczM9T7lXVTRf2aj5fzkZ-8GkpepODltvPVfp1lVW6ezMal6QfQKDdQfrhqvbphLZuXYuNq1Z_U8DDe3uVOh6hsVKa8ibOwHNA4896PH-mo405rvYYTxpGa9sJCtAjDRHHfl4C8iaQFxLtKQNKvjkqIh1=w1661-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32512020-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - FEES - Mẫu thiết kế Phiếu thu thêm mã phòng khám và tên phòng khám theo bệnh nhân
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/574

![](https://files.catbox.moe/qn4aoi.gif)

## [v.3.25.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511270-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md). Lưu ý: các stent từ thứ 2, 3 và 4 phải cùng mã hàng hóa.
![](https://lh3.googleusercontent.com/pw/AP1GczNQ2ykZsOMhwb4G7fQwyrT0CV1v4yTGhqhwIUTIrLMaUwuogeYD4JyxoLO4h-JeZE3txr1ubHoydjZmkRdKiGjC1idZQvWbis4r12TamYBgsbf8mENsA5CwTTwuJSaKCh9bog9BaSL2XSZlv4EvQ89X=w1661-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1124.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511240-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - FEES - Mẫu thiết kế Phiếu thu thêm mã phòng khám và tên phòng khám theo bệnh nhân
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/574

![](https://files.catbox.moe/xmsdtn.png)

![](https://files.catbox.moe/mdbw8o.png)

## [v.3.25.1114.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511143-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511143-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511143-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới
- ✨: Bổ sung cấu hình `custName` để trả lời đối với bước verify của đối tác, nếu có cấu hình sẽ lấy giá trị này gửi cho đối tác. Cấu trúc sẽ giống với cấu hình `"01":"9TNHLXS{{billNumber}}"`.
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/14/DESKTOP-2FLMTI6-explorer-2025-11-14-16h00p05.896.png)

## [v.3.25.1114.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511142-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới
- ✨: Bổ sung cấu hình `custName` để trả lời đối với bước verify của đối tác, nếu có cấu hình sẽ lấy giá trị này gửi cho đối tác. Cấu trúc sẽ giống với cấu hình `"01":"9TNHLXS{{billNumber}}"`.

## [v.3.25.1114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511141-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới
- ✨: Bổ sung gửi toàn bộ thông tin liên quan tới QRCode lên

## [v.3.25.1114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511140-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới
- ✨: Bổ sung chức năng gửi các thông tin thanh toán lên serverQR để phục vụ cho bank thực hiện nghiệp vụ verify số tiền trước khi xác nhận thanh toán.
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/14/DESKTOP-2FLMTI6-sidekick-2025-11-14-08h17p42.333.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/14/DESKTOP-2FLMTI6-explorer-2025-11-14-08h23p11.344.png)

## [v.3.25.1107.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511070-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees thu tiền bệnh nhân nội trú sai so với tiền bảng kê 6556 (BV ĐKTPCT) - LOI - dh-issue- #605
- 🐛:  ***Chỉnh lỗi thu tiền sai số tiền khi có chi phí stent2, trường hợp có phiếu thu trước, phiếu thu sau có phát sinh stent2.***
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/07/DESKTOP-2FLMTI6-explorer-2025-11-07-18h12p40.739.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/07/DESKTOP-2FLMTI6-explorer-2025-11-07-18h12p34.815.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/605

## [v.3.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511040-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: Bảng kê chi tiết theo bệnh nhân load chưa đúng giá tiền thuốc - VTYT - LOI - dh-issue- #604
- 🐛:  ***Chỉnh chức năng xuất Excel không làm tròn lên..*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/04/DESKTOP-2FLMTI6-explorer-2025-11-04-15h38p37.071.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/604#issuecomment-18322

## [v.3.25.1103.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32511030-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: Bảng kê chi tiết theo bệnh nhân load chưa đúng giá tiền thuốc - VTYT - LOI - dh-issue- #604
- 🐛:  ***Chỉnh lại phương cách làm tròn chi tiết chi phí.***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/03/DESKTOP-2FLMTI6-explorer-2025-11-03-19h37p05.581.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/604#issuecomment-18204

## [v.3.25.1023.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510234-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510234-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510234-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees: Lỗi khi thay thế hóa đơn
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/64

- Fix phát sinh lỗi khi thay thế HDDT VAT phát hành loại MTT GTGT
- Giữ nguyên generalInvoiceInfo.transactionUuid khi thay thế HDDT Viettel.

![](https://files.catbox.moe/dc7vdr.png)

## [v.3.25.1023.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510233-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510233-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510233-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees: Lỗi khi thay thế hóa đơn
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/64

![](https://files.catbox.moe/uzi31d.png)

## [v.3.25.1023.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510232-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Tách chi tiết nội dung thu khi lập HDDT. - YEUCAU - dh-issue- #510
- ✨:  ***Chỉnh lỗi không lấy được tên đối với chi tiết thuốc trong phần còn lại của các item trong hóa đơn.***
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-23-14h52p04.921.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/510#issuecomment-17490

## [v.3.25.1023.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510231-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Tách chi tiết nội dung thu khi lập HDDT. - YEUCAU - dh-issue- #510
- ✨:  ***Chỉnh lỗi không lấy được tên đối với chi tiết thuốc trong phần còn lại của các item trong hóa đơn.***
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-23-14h32p37.649.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/510#issuecomment-17490

## [v.3.25.1023.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Tách chi tiết nội dung thu khi lập HDDT. - YEUCAU - dh-issue- #510
- ✨:  ***Chỉnh lỗi không lấy được tên đối với chi tiết thuốc trong phần còn lại của các item trong hóa đơn.***
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-23-08h18p51.470.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/510#issuecomment-17490

## [v.3.25.1022.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510220-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Báo cáo bảng kê thu chi check đồng chi trả BHYT (BV Thạnh Trị) - LOI - dh-issue- #585
- 🐛:  ***Cảnh báo, không cho phép chọn thể hiện Đồng chi trả đối với Tab Tạm ứng và Phiếu chi.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-22-15h08p31.871.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-22-15h08p43.860.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/585#issuecomment-17407

## [v.3.25.1021.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510211-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees - Phước Long - TOLAPTRINH - dh-issue- #56
- ✨:  ***Chỉnh lỗi tính sai chi phí nguồn khác (chỉ phần bệnh nhân trả thuộc nguồn khác, BHYT vẫn thanh toán phần thuộc đồng chi trả).*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-21-14h27p19.022.png)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/56

## [v.3.25.1021.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510210-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Tách chi tiết nội dung thu khi lập HDDT. - YEUCAU - dh-issue- #510
- ✨:  ***Xử lý riêng theo mã bệnh viện: 92130.*** Tách chi chi tiết đối với phiếu thu không có chi phí BHYT, nếu có Kho DV và Loại VX, sẽ tách riêng chi tiết từng dòng, ngược lại Tổng hợp lại theo lý do thu. 
- ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-21-11h43p53.668.png)
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-21-11h43p18.629.png)
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-21-11h42p38.573.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/510

## [v.3.25.1018.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510180-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees - Phước Long - TOLAPTRINH - dh-issue- #56
- ✨:  ***Bổ sung bảng kê chi tiết theo bệnh nhân chọn lọc được bệnh nhân ra viện/đang điều trị.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-18-19h54p13.592.png)
- ✨: ***Cần tách theo dõi chi phí theo đối tượng hợp đồng vì ( đơn vị hđ thanh toán sau đợt hđ)*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-18-19h54p38.509.png)
- ✨: ***Tính Chi phí nguồn khác đã thanh toán vẫn hiện bên chưa thu*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-18-21h00p37.997.png)
- ✨: ***Theo dõi chi phí ngoại trú lấy sai chi phí phát sinh ( chưa thể hiện được tổng chi phí điều trị/ bhyt thanh toán/ đã thu/ chưa thua)*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-18-21h10p51.598.png)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/56

## [v.3.25.1016.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510161-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: Load sai tiền bệnh nhân cùng chi trả khi có chứng nhận miễn - LOI - dh-issue- #575
- 🐛:  ***Chỉnh lỗi tính sai phần trăm thu khi có miễn chi trả CLS.*** ![](https://i.vgy.me/ZldlID.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/575#issuecomment-16968

## [v.3.25.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510160-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới

## [v.3.25.1012.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510120-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới

## [v.3.25.1010.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees: Cố định nút Lập hóa đơn điện tử
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/488

![](https://i.vgy.me/QM3s5T.png)

## [v.3.25.1009.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510092-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Thay đổi thao tác xem trạng thái thanh toán QR - YEUCAU - dh-issue- #509
- ✨: Bổ sung số HDDT trên bảng kê biên lai Thu tự do, thu nợ
- ✨: Bảng kê theo dõi chi phí điều trị BANT - Chỉ lấy theo đợt (vì theo ngày xem như ngoại trú)
- ✨: Bảng kê theo dõi chi phí điều trị, chi phí đã thu chỉ loại bỏ những phiếu thu tự do, thu nợ 
- ✨:  ***Bổ sung trạng thái thanh toán chứng từ khi click phiếu thu.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-09-15h43p01.620.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/509

## [v.3.25.1009.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510091-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees: Bổ sung danh sách bệnh nhân nội trú có chi phí phát sinh chưa thu - YEUCAU - dh-issue- #469
- ✨:  ***Chỉnh lỗi khi không có dữ liệu.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-%25pn-2025-10-01-09h52p01.641.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-01-09h51p09.424.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/469

## [v.3.25.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung số HDDT trên bảng kê biên lai Thu tự do, thu nợ
- ✨: Bảng kê theo dõi chi phí điều trị BANT - Chỉ lấy theo đợt (vì theo ngày xem như ngoại trú)
- ✨: Bảng kê theo dõi chi phí điều trị, chi phí đã thu chỉ loại bỏ những phiếu thu tự do, thu nợ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/469

## [v.3.25.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung Xử lý tác động vào check tất cả thuốc và check tất cả CLS khi thực hiện nghiệp vụ chỉnh để cập nhật lại chi phí đã thay đổi sau khi phiếu thu đã lập HDDT
- 🐛: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/338

![](https://i.vgy.me/ZPg3ON.png)

## [v.3.25.1003.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix Lưu thiếu thông tin sobl_hddt_old sau khi thay thế 0 đồng, lấy ngày hệ thống làm ngày hoá đơn để thay thế 0 đồng cho nghiệp vụ xoá HDDT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/338
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307

![](https://i.vgy.me/xRm2B1.gif)

## [v.3.25.1002.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510021-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung nghiệp vụ xoá bằng cách thay thế hoá đơn 0 đồng cho HDDT VNPT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/338
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307

- Theo mô tả : [MO_TA_BO_SUNG_NGHIEP_VU_CHINH_VA_XOA_CHO_PHIEU_THU_DA_LAP_HDDT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/MO_TA_BO_SUNG_NGHIEP_VU_CHINH_VA_XOA_CHO_PHIEU_THU_DA_LAP_HDDT.md)

Dữ liệu test : binh_tmd_tgg_tenthuoc

![](https://i.vgy.me/JzOEGa.png)

## [v.3.25.1002.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - FEES: Các vấn đề liên quan nghiệp vụ HĐĐT.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/338
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307

- Bổ sung nghiệp vụ xoá bằng cách thay thế hoá đơn 0 đồng cho HDDT : MISA, Viettel, VAT

- Theo mô tả : [MO_TA_BO_SUNG_NGHIEP_VU_CHINH_VA_XOA_CHO_PHIEU_THU_DA_LAP_HDDT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/MO_TA_BO_SUNG_NGHIEP_VU_CHINH_VA_XOA_CHO_PHIEU_THU_DA_LAP_HDDT.md)

Dữ liệu test :

MISA : binh_bvhhtmct_misa
VAT : binh_dbnhidong_diachi_haiphong
Viettel : binh_pkhoangminh

![](https://i.vgy.me/6UPJls.png)

## [v.3.25.1001.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32510010-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees: Bổ sung danh sách bệnh nhân nội trú có chi phí phát sinh chưa thu - YEUCAU - dh-issue- #469
- ✨:  ***Chỉnh lỗi khi không có dữ liệu.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-%25pn-2025-10-01-09h52p01.641.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-01-09h51p09.424.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/469

## [v.3.25.0930.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509301-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung thông tin CCCD và QHNS vào Form Thu tự do
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/319

![](https://i.vgy.me/VsO9vn.png)

## [v.3.25.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509300-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix gán sai chuỗi thay thế của cấu hình vào sai field HDDT MISA
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/344

- 1 thuế

![](https://i.vgy.me/26OV6Y.png)

- Nhiều thuế

![](https://i.vgy.me/xKoUFS.png)

![](https://i.vgy.me/VHUjsK.png)

## [v.3.25.0927.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509271-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees: Bổ sung danh sách bệnh nhân nội trú có chi phí phát sinh chưa thu - YEUCAU - dh-issue- #469
- ✨:  ***Bổ sung báo số tiền trên phiếu thu theo bệnh nhân.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-27-14h42p46.910.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-27-18h03p47.096.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/469

## [v.3.25.0927.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509270-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Fees: Bổ sung danh sách bệnh nhân nội trú có chi phí phát sinh chưa thu - YEUCAU - dh-issue- #469
- ✨:  ***Bổ sung báo số tiền trên phiếu thu theo bệnh nhân.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-27-14h42p46.910.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-27-18h03p47.096.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/469

## [v.3.25.0926.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees Form Thu viện phí Ngoại trú, Nội trú, BA Ngoại trú: máy tính có độ phân giải 2560x1600 cũng không nhìn thấy phiếu đã thu
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/518

- Tăng minimum size cho lưới phiếu thu để xuất hiện thanh cuộn

![](https://i.vgy.me/Ei5vBG.gif)

## [v.3.25.0926.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees: BV Ô Môn: Fees thu sai chi phí thẻ BHYT 2
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/499

![](https://i.vgy.me/lJRfja.png)

## [v.3.25.0924.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509242-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees: Không xuất được file Excel chi tiết viện phí ra viện nội trú - YEUCAU - dh-issue- #466
- ✨: ***Bỏ chức năng bắt Xuất Excel theo `OtherLicense.FeesBCChiTietNoiTruRaVien`*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-24-19h38p38.572.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/466

## [v.3.25.0924.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509241-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thay đổi logo QR Phước Long ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-24-08h33p02.908.png)

## [v.3.25.0924.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thay đổi logo QR Phước Long ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-24-08h33p02.908.png)

## [v.3.25.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Ràng buộc nếu mã QHNS có giá trị bắt buộc có 7 ký tự theo Nghị định 70
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/372
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/319

![](https://i.vgy.me/zpaPf4.png)

## [v.3.25.0919.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Tự động scroll phần thông tin phiếu thu nếu thu nhỏ form hoặc độ phân giải thấp
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/518

![](https://i.vgy.me/kOfQ0e.png)

## [v.3.25.0918.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung thông tin CCCD và QHNS theo Nghị định 70
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/319
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/372

![](https://i.vgy.me/aVpa2Z.png)

![](https://i.vgy.me/9Ft41c.png)

---

- Viettel [](https://i.dh-his.com/hdhiswork/YEUCAU/issues/319)

![](https://i.vgy.me/RXAQJ3.png)

---

- VAT V5

![](https://i.vgy.me/K54LGq.png)

- VAT V6 (Đối tác phản hồi do design trên site test bị sai biến nên thể hiện MST sai)

![](https://i.vgy.me/I0yvPy.png)

![](https://i.vgy.me/kjdErK.png)

---

- VNPT - MTT

![](https://i.vgy.me/pH1oLJ.png)

- VNPT HD

![](https://i.vgy.me/9gkRJq.png)

## [v.3.25.0910.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509101-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees: Lập hóa đơn điện tử liên tục
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/18

![](https://i.vgy.me/4OqbnN.png)

## [v.3.25.0910.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Lập hóa đơn điện tử bị sai tên thuốc.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/491

- Cập nhật thư viện Xử trí lại sẽ không Replace ký tự "." khi lập HDDT cho phiếu thu nhà thuốc và sử dụng option chi tiết theo hàng hoá

![](https://i.vgy.me/u20mbd.png)

## [v.3.25.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32509090-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: Thao tác bỏ chọn chi phí không tương tác với người dùng. - LOI - dh-issue- #452
- 🐛:  ***Chỉnh lỗi không chọn được thuốc.*** ![](https://live.staticflickr.com/65535/54775479463_509e194314_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/452

## [v.3.25.0829.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Medicine: Không cập nhật VAT khi nhập chứng từ vào danh mục thuốc của Nhà thuốc
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/344

-  Bổ sung lấy chuỗi thể hiện cho các mặt hàng không chịu thuế khi lập hoá đơn điện tử, áp dụng cho HDDT VAT và Viettel

![](https://i.vgy.me/Oz0mIl.png)

![](https://i.vgy.me/zKdlqc.png)

## [v.3.25.0828.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees: Cấu hình thu nhà thuốc tách với viện phí.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/394

- Chỉ chi phí nhà thuốc nếu cấu hình máy có check Viện phí nhà thuốc [issues/394](https://i.dh-his.com/hdhiswork/YEUCAU/issues/394)

![](https://i.vgy.me/pRw1ax.png)

![](https://i.vgy.me/86Ouiz.png)

- Cập nhật script hỗ trợ Bảng kê tổng hợp theo dịch vụ bị dư chi phí do double dữ liệu bảng congno 1 số BN [issues/477](https://i.dh-his.com/hdhiswork/LOI/issues/477)

![](https://i.vgy.me/1x9iPX.png)

![](https://i.vgy.me/3TFAbo.png)

- Đối với bệnh nhân maba :2025013865 cần lấy báo cáo từ ngày 26/07 bao gồm các phiếu thu chênh lệch trước đó sẽ ra đúng kết quả

![](https://i.vgy.me/F6wPmQ.png)

## [v.3.25.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix sai cách tính nếu có nhiều bệnh nhân có chi phí stent 2 trên báo cáo Theo dỗi chi phí điều trị
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/427

- Dữ liệu test : `an_timmach_ct_f_11082025`

![](https://i.vgy.me/2XWyAe.png)

![](https://i.vgy.me/cYUalI.png)

## [v.3.25.0819.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508191-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix sai giá trị OrgInvoiceType khi lập HDDT MISA
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/339

![](https://i.vgy.me/Fb783W.png)

## [v.3.25.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Sai chi phí báo cáo Theo dỗi chi phí điều trị, Không set được giờ lấy báo cáo tại Form Lập hoá đơn tổng
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/427
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/436

- Fix load sai chi phí tại Báo cáo Theo dỗi chi phí điều trị nội trú bị double chi phí stend 2 [LOI/issues/427](https://i.dh-his.com/hdhiswork/LOI/issues/427)

![](https://i.vgy.me/rO3O1N.png)

- Fix không chỉnh được giờ lấy báo cáo tại Form lập hoá đơn tổng [LOI/issues/436](https://i.dh-his.com/hdhiswork/LOI/issues/436)

![](https://i.vgy.me/bfjpaU.gif)

## [v.3.25.0814.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - FEES: Bổ sung nghiệp vụ thay thế HDDT MISA
- 🐛: Fix lỗi sai chuỗi phần trăm thuế khi gửi HDDT VAT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/391
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/339

- Fix lỗi sai chuỗi phần trăm thuế khi gửi HDDT VAT [YEUCAU/issues/391](https://i.dh-his.com/hdhiswork/YEUCAU/issues/391)

![](https://i.vgy.me/k5wGkI.png)

- Bổ sung thông tin CCCD và QHNS cho HDDT MISA [YEUCAU/issues/339](https://i.dh-his.com/hdhiswork/YEUCAU/issues/339)

- Theo Mô tả : [BO_SUNG_THONG_TIN_CCCD_VA_QHNS_CHO_HDDT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_THONG_TIN_CCCD_VA_QHNS_CHO_HDDT.md)

- Bổ sung option tự động lấy CCCD vào thông tin phiếu thu

![](https://i.vgy.me/JcsjZ2.png)

- Ràng buộc nhập thông tin QHNS

![](https://i.vgy.me/7l2a3c.png)

![](https://i.vgy.me/yMoQHM.png)

+ Bổ sung nghiệp vụ thay thế hoá đơn MISA

- Hoá đơn đầu

![](https://i.vgy.me/QL5XFk.png)

- Hoá thay thế

![](https://i.vgy.me/LqoGDT.png)

- Đã thể hiện được thông tin CCCD và QHNS

![](https://i.vgy.me/OkMXrJ.png)

## [v.3.25.0813.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees/Printer: Bổ sung cấu hình số lẻ cho hóa đơn GTGT MTT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/391

![](https://i.vgy.me/slIX9M.png)
![](https://i.vgy.me/hyx74V.png)

## [v.3.25.0801.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508011-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không thể hiện được chi tiết theo mặt hàng cho hoá đơn nhà thuốc
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/292

![](https://i.vgy.me/AwB9Rc.png)

## [v.3.25.0801.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32508010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix hiển thị sai thông tin tên CTY hoá đơn VAT MTT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

![](https://i.vgy.me/TBf9ks.png)

## [v.3.25.0724.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ điều chỉnh/thay thế HĐĐT đối với Hóa đơn điện tử - VAT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

- Cập nhật thay đổi fix lỗi không sử dụng được nút Lập và in hoá đơn điện tử

![](https://i.vgy.me/7sP7bq.png)

## [v.3.25.0722.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn nháp đối với HĐĐT của VNPT #257
	- Cập nhật:
	![](https://i.vgy.me/QXXENl.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/257

## [v.3.25.0720.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507200-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - FEES - Chứng từ đã thu không hiển thị trong báo cáo Bảng kê thu chi ngoại trú - LOI - dh-issue- #410
- 🐛:  ***Chỉnh lỗi lấy thiếu phiếu thu trên bảng kê thu chi (trường hợp mabn=makb).*** ![](https://staging-jubilee.flickr.com/65535/54666332234_4c2f71d5cc_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/410

## [v.3.25.0718.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi luôn lập hoá đơn mới khi thay thế Hoá đơn V5 (HDDT VAT)
- 🐛: Fix lỗi thiếu thông tin thuế khi lập và thay thế Hoá đơn MTT V6 (HDDT VAT)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

- Fix lỗi luôn lập hoá đơn mới khi thay thế Hoá đơn V5
![](https://live.staticflickr.com/65535/54662689075_71c6d18c96_b.jpg)


- Sửa lỗi cho Hoá đơn MTT V6
- Bổ sung thông tin gán cho amountWithoutDiscount = tổng tiền trước thuế
- Bổ sung thông tin gán cho Products.totalAmountWithoutDiscount = tổng tiền trước thuế
- Bổ sung thông tin gán cho Products.totalTaxAmount = tổng tiền thuế
- Điều chỉnh làm tròn thành tiền và tính %VAT theo thành tiền đã làm tròn để khớp với tổng tiền hoá đơn

![](https://live.staticflickr.com/65535/54661525162_14bb89e18b_b.jpg)

## [v.3.25.0717.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn nháp đối với HĐĐT của VNPT #257
	- Cập nhật:
	+ Bổ sung cấu hình: chọn thực hiện hóa đơn nháp
	![](https://i.vgy.me/YzsjHx.png)
	
	+ Lưu hóa đơn nháp không có số
	![](https://i.vgy.me/rTOjUv.png)

	+ Xóa hóa đơn nháp tại HIS
	![](https://i.vgy.me/5khVOg.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/257

## [v.3.25.0717.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn nháp đối với HĐĐT của VNPT #257
	- Cập nhật:
	+ Bổ sung cấu hình: chọn thực hiện hóa đơn nháp
	![](https://i.vgy.me/QXxDlp.png)
	
	+ Lưu hóa đơn nháp không có số
	![](https://i.vgy.me/rTOjUv.png)

	+ Xóa hóa đơn nháp tại HIS
	![](https://i.vgy.me/5khVOg.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/257

## [v.3.25.0715.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	+ tham số: baohiem.tinhvuotmuc = 0
	![](https://i.vgy.me/hlrFEI.png)
	+ tham số: baohiem.tinhvuotmuc = 1
	![](https://i.vgy.me/clJNs4.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/294
<<<<<<< HEAD

## [v.3.25.0715.0]()
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	+ tham số: baohiem.tinhvuotmuc = 0
	![](https://i.vgy.me/hlrFEI.png)
	+ tham số: baohiem.tinhvuotmuc = 1
	![](https://i.vgy.me/clJNs4.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/294
=======

## [v.3.25.0710.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi khi lập HDDT VAT MTT cho phiếu thu nhà thuốc đối với các mặt hàng có đơn giá lẻ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

- Làm tròn 4 số thập phân cho đơn giá và thành tiền trước thuế khi lập HDDT VAT MTT

![](https://live.staticflickr.com/65535/54644870591_0f23892ec7_b.jpg)

## [v.3.25.0708.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507080-NasDHSolutions.json)</sup></sup></sub>
x thiếu VAT và tính sai thành tiền trước thuế khi lập HDDT VAT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/397
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

- Option thuế cho nhà thuốc áp dụng cho trường : Thuế xuất mặc định cho phiếu thu nhà thuốc

![](https://live.staticflickr.com/65535/54639757757_bb476e0b2e_b.jpg)

- Fix không thể hiện VAT trên HDDT, lấy giá trị tổng tiền hàng hoá dịch vụ là tổng tiền trước thuế.

![](https://live.staticflickr.com/65535/54639823417_6b5501c997_b.jpg)

## [v.3.25.0707.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507071-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: BV Tâm Phúc - Fees tính tiền bệnh nhân cùng chi trả khi chưa vượt ngưỡng thu tiền cùng chi trả - LOI - dh-issue- #394
- 🐛:  ***Chỉnh lỗi xem lại chứng từ, không có chi phí thuộc phiếu thu trước đó (phiếu thu chưa tới ngưỡng).*** ![](https://live.staticflickr.com/65535/54638786824_839bd723c8_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/394

## [v.3.25.0707.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507070-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: BV Tâm Phúc - Fees tính tiền bệnh nhân cùng chi trả khi chưa vượt ngưỡng thu tiền cùng chi trả - LOI - dh-issue- #394
- 🐛:  ***Chỉnh lỗi xem lại chứng từ, không có chi phí thuộc phiếu thu trước đó (phiếu thu chưa tới ngưỡng).*** ![](https://live.staticflickr.com/65535/54638786824_839bd723c8_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/394

## [v.3.25.0704.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507040-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: BV Tâm Phúc - Fees tính tiền bệnh nhân cùng chi trả khi chưa vượt ngưỡng thu tiền cùng chi trả - LOI - dh-issue- #394
- 🐛:  ***Bổ sung tính Tổng chi phí BH đối với những phần thuốc đã thu.*** 
- 🐛:***Chỉnh lỗi sai phần trăm thu khi chọn phiếu thu, tính đồng chi trả thiếu thuốc.***![](https://live.staticflickr.com/65535/54632094700_abecf3d23a_b.jpg)![](https://live.staticflickr.com/65535/54631791416_26580f0f55_b.jpg)![](https://live.staticflickr.com/65535/54632094230_27ae4f30cb_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/394

## [v.3.25.0703.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507031-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung chức năng cấu hình sử dụng riêng cho HĐĐT nhà thuốc. - YEUCAU - dh-issue- #292
- ✨:  ***Bổ sung chức năng xử lý riêng đối với đối tác VPNT khi kết nối HDDT, giành cho cấu hình riêng URL với Viện phí.*** ![](https://live.staticflickr.com/65535/54628952817_778f61d189_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/292

## [v.3.25.0703.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507030-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: BV Tâm Phúc - Fees tính tiền bệnh nhân cùng chi trả khi chưa vượt ngưỡng thu tiền cùng chi trả - LOI - dh-issue- #394
- 🐛:  ***Bổ sung tính Tổng chi phí BH đối với những phần thuốc đã thu.*** ![](https://live.staticflickr.com/65535/54628754317_e856c1043b_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/394

## [v.3.25.0702.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507022-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507022-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507022-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: BV Tâm Phúc - Fees tính tiền bệnh nhân cùng chi trả khi chưa vượt ngưỡng thu tiền cùng chi trả - LOI - dh-issue- #394
- 🐛:  ***Thêm xử lý, nếu sử dụng tham số chenhlechgiathuoc, thì lấy tiền bảo hiểm để tính ngưỡng thu.*** ![](https://live.staticflickr.com/65535/54627050882_1e4f1740d7_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/394

## [v.3.25.0702.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507021-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix sai trạng thái thuchi.nhathuoc khi lập phiếu thu khi đã có phiếu thu nhà thuốc trước
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

![](https://live.staticflickr.com/65535/54628006379_aa83d6b493_b.jpg)

## [v.3.25.0702.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32507020-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees: BV Tâm Phúc - Fees tính tiền bệnh nhân cùng chi trả khi chưa vượt ngưỡng thu tiền cùng chi trả - LOI - dh-issue- #394
- 🐛:  ***Chỉnh lỗi khi làm mới danh sách bệnh nhân.*** ![](https://live.staticflickr.com/65535/54627964675_4388a621eb_b.jpg)
- 🐛:  ***Chỉnh lỗi tính %BHYT khi chưa tới ngưỡng.*** ![](https://live.staticflickr.com/65535/54627872714_8d1346546f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/394

## [v.3.25.0627.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix set sai trạng thái thuchi.nhathuoc khi chỉnh chứng từ gây ra lỗi khi thay thế hoá đơn điện tử
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/248

![](https://live.staticflickr.com/65535/54616797118_77d9dc027d_b.jpg)

## [v.3.25.0624.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi không in được HDDT VAT MTT, không thay thế được HDDT VNPT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/281
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/248


- Fix lỗi In hoá đơn VAT máy tính tiền phát sinh lỗi không in được.

![](https://live.staticflickr.com/65535/54610729886_e4bb7cd136_b.jpg)

---

- Fix lỗi không thay thế được hoá đơn VNPT

- Hoá đơn lập mới ban đầu

![](https://live.staticflickr.com/65535/54610978944_acd389604b_b.jpg)

- Thay thế 2 lần

![](https://live.staticflickr.com/65535/54611109165_475b9b225b_b.jpg)

## [v.3.25.0623.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506231-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lấy sai giá trị gán vào hddtprefixfkey gây ra lỗi thay thế từ lần thứ 2 trở đi
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/248

- Gán lại giá trị cho thuchi.hddtprefixfkey từ result trả về khi thay thế hoá đơn

![](https://live.staticflickr.com/65535/54608328926_e48117ff5f_b.jpg)

## [v.3.25.0623.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ điều chỉnh/thay thế HĐĐT đối với Hóa đơn điện tử - VAT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/248

- Bổ sung thay thế hoá đơn điện tử khi chỉnh phiếu thu
- Lưu thông tin sobl_hddt vào sobl_hddt_old khi chỉnh phiếu thu đã lập HDDT

- Bổ sung option sử dụng HDDT theo Máy tính tiền
- Bổ sung phát hành hoá đơn máy tính tiền theo loại Hoá đơn bán hàng và hoá đơn GTGT
- Bổ sung thay thế hoá đơn Máy tính tiền khi chỉnh phiếu thu.

![](https://live.staticflickr.com/65535/54607283776_56928e38f6_b.jpg)
![](https://live.staticflickr.com/65535/54607629113_cddf391b7d_b.jpg)

## [v.3.25.0619.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VNPT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/281
- 📕: Thay đổi cách lấy quyen_hddt trong chuỗi trả về khi thay thế do khác cấu trúc với chuỗi phát hành mới 

- Fix lỗi không lấy được chuỗi gán vào giá trị cho thuchi.quyen_hddt.
- Lưu thông tin thuchi.sobl_hddt_old khi chỉnh.
![](https://live.staticflickr.com/65535/54599461965_5d548a9a6b_b.jpg)
![](https://live.staticflickr.com/65535/54599150026_b19edda680_b.jpg)

## [v.3.25.0618.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506180-NasDHSolutions.json)</sup></sup></sub>
 - Bổ sung hàm xử lý hóa đơn điện tử VIETTEL
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/282

- Bổ sung chức năng mở khoá thay thế HDDT
![](https://live.staticflickr.com/65535/54597695294_c5c774a88f_b.jpg)

## [v.3.25.0616.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VIETTEL
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/282

- Lưu thêm thông tin thuchi sobl_hddt_old (số HDDT cũ), ghi nhật ký thêm thông tin số biên lai HDDT(nếu có) khi chỉnh chứng từ.
- Lấy đầy đủ chuỗi cho số biên lai HDDT khi gửi thay thế
![](https://live.staticflickr.com/65535/54591131832_bfd709e89f_c.jpg)
![](https://live.staticflickr.com/65535/54592228919_4f065cca75_b.jpg)

## [v.3.25.0615.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VNPT #281
	- Cập nhật: bổ sung hàm thay thế hóa đơn, máy tính tiền
	Xuất lần 1:
	![](https://i.vgy.me/yeJKbp.png)
	Chỉnh sửa, thay thế hóa đơn:
	![](https://i.vgy.me/xwZz03.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/281
<<<<<<< HEAD

## [v.3.25.0615.0]()
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VNPT #281
	- Cập nhật: bổ sung hàm thay thế hóa đơn, máy tính tiền
	Xuất lần 1:
	![](https://i.vgy.me/yeJKbp.png)
	Chỉnh sửa, thay thế hóa đơn:
	![](https://i.vgy.me/xwZz03.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/281
=======

## [v.3.25.0613.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VIETTEL
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/282

![](https://live.staticflickr.com/65535/54586416130_ce584cf90b_b.jpg)
![](https://live.staticflickr.com/65535/54586295104_43a037e4f7_b.jpg)

## [v.3.25.0611.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32506110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

- Tách riêng dòng cho mỗi phiếu thu và BH chi trả trên danh sách đồng bộ

![](https://live.staticflickr.com/65535/54580828022_c8353940dc_b.jpg)

## [v.3.25.0531.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505311-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Lập hóa đơn điện tử theo cấu hình riêng. - YEUCAU - dh-issue- #278
- ✨:  ***Bổ sung cấu trúc hỗ trợ cấu hình chức năng HDDT-MTT đối với kết nối VNPT.*** ![](https://live.staticflickr.com/65535/54557366089_8f19334b14_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/278

## [v.3.25.0531.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505310-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Lập hóa đơn điện tử theo cấu hình riêng. - YEUCAU - dh-issue- #278
- ✨:  ***Bổ sung cấu trúc hỗ trợ cấu hình chức năng HDDT-MTT đối với kết nối VNPT.*** ![](https://live.staticflickr.com/65535/54554444097_c4b438bd88_b.jpg)![](https://live.staticflickr.com/65535/54555659210_389ba462ea_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/278

## [v.3.25.0530.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505301-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung cấu hình gen QR theo từng đối tác riêng. - YEUCAU - dh-issue- #228
- ✨:  ***Chỉnh lỗi không lấy được QRSacombank theo chuẩn VietQR.*** ![](https://live.staticflickr.com/65535/54555615049_42d225d6f0_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/228

## [v.3.25.0530.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505300-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung cấu hình gen QR theo từng đối tác riêng. - YEUCAU - dh-issue- #228
- ✨:  ***Chỉnh lỗi không lấy được QRSacombank theo chuẩn VietQR.*** ![](https://live.staticflickr.com/65535/54555615049_42d225d6f0_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/228

## [v.3.25.0527.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

- Fix Lấy thiếu địa chỉ cho phiếu thu lên danh sách gửi Misa

![](https://i.ibb.co/nMpGwHKj/1y4brce-NRx.png)

## [v.3.25.0527.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

- Fix lỗi xem lịch sử bệnh không được theo ngày bắt đầu và ngày kết thúc
- Lấy danh sách gửi Misa tách theo bệnh nhân và phiếu thu

![](https://i.ibb.co/svhB6fsR/O31l2f-Gt-T4.png)
![](https://i.ibb.co/rf6GkYMG/chrome-Xf7-Lxi7lj0.png)

## [v.3.25.0521.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505210-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - FEES - Lập hóa đơn tổng - Cả bệnh viện > In bảng kê chi tiết - Thu phí > Địa chỉ bệnh nhân không hiển thị - LOI - dh-issue- #320
- 🐛:  ***Chỉnh lỗi thiếu diachi trên trang in các phiếu chi tiết.*** ![](https://live.staticflickr.com/65535/54535359963_bdfa358463_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/320

## [v.3.25.0520.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505201-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - FEES - Thu tự do đã in chứng từ - thực thu vẫn chỉnh được số tiền - LOI - dh-issue- #317
- 🐛:  ***Khóa control Thực thu khi lưu chứng từ.*** ![](https://live.staticflickr.com/65535/54532444663_3503afb340_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/317

## [v.3.25.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung cấu hình gen QR theo từng đối tác riêng. - YEUCAU - dh-issue- #228
- ✨:  ***Bổ sung sinh QR đối với đối tác HDBank, Sacombank theo chuẩn VietQR.*** ![](https://live.staticflickr.com/65535/54532084678_8e20e46734_b.jpg)![](https://live.staticflickr.com/65535/54530964757_9b3ef7c2c2_b.jpg)![](https://live.staticflickr.com/65535/54532087503_431061ec99_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/228

## [v.3.25.0513.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Fees Ghi nhận sai chi phí tiện ích khi lập phiếu thu và báo cáo biên lai thu
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/276

- Set tiền bệnh nhân trả tiện ích về 0 trước khi kiểm tra và gán lại số tiền bệnh nhân trả tiện ích nếu có khi lập phiếu thu

## [v.3.25.0509.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505090-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - FEES - Trang in Phiếu thu - LOI - dh-issue- #288
- 🐛:  ***Chỉnh lỗi double chi phí khi in.*** ![](https://i.imgur.com/2UJ0q8A.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/288

## [v.3.25.0508.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505080-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - FEES - Trang in Phiếu thu - LOI - dh-issue- #288
- 🐛:  ***Chỉnh lỗi double chi phí, Xử lý thêm giá trị các para theo thông tin phiếu thu.*** ![](https://i.imgur.com/SaY6DKa.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/288

## [v.3.25.0507.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32505070-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - FEES - Trang in Phiếu thu - LOI - dh-issue- #288
- 🐛:  ***Xử lý thêm giá trị các para theo thông tin phiếu thu.*** ![](https://i.imgur.com/SaY6DKa.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/288

## [v.3.25.0422.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504221-NasDHSolutions.json)</sup></sup></sub>

- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.25.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Nghĩa Hành: Mẫu phiếu thu mặc định không in đủ địa chỉ bệnh nhân (không xuống hàng) khi địa chỉ dài
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/255

![](https://i.imgur.com/PrTDBq6.png)

## [v.3.25.0418.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees BC Theo dõi chi phí bệnh nhân nội trú tính sai tổng tiền P.Sinh thực tế (BV Ung Bướu)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/235

![](https://i.imgur.com/HlwrvA3.png)

## [v.3.25.0417.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504170-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees thu tiền bệnh nhân ngoại trú (BV Phụ Sản) - LOI - dh-issue- #242
- 🐛:  ***Xử lý cập nhật theo các Cận lâm sàng do người dùng chọn để đúng số tiền. Đối với những phiếu thu đã lập bị sai, phải xóa lập lại.***![](https://i.imgur.com/Uskwt92.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/242

## [v.3.25.0409.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504091-NasDHSolutions.json)</sup></sup></sub>

- 🐛:  Lỗi: Báo cáo biên lai thu hiển thị sai các cột chi phí - LOI - dh-issue- #202
- 🐛:  ***Xử lý lại tiện ích, chỉ tách tiện ích ích đối với Chi phí nhà thuốc (loại trừ các phiếu thu tự do).*** ![](https://i.imgur.com/C1FTB5D.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/202

## [v.3.25.0409.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504090-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi: Báo cáo biên lai thu hiển thị sai các cột chi phí - LOI - dh-issue- #202
- 🐛:  ***Xử lý lại tiện ích, chỉ tách tiện ích ích đối với Chi phí nhà thuốc.*** ![](https://i.imgur.com/C1FTB5D.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/202

## [v.3.25.0404.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32504040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

- Fix lỗi họ tên hoặc địa chỉ chứa ký tự đặc biệt
![](https://i.imgur.com/ezDid4W.png)

## [v.3.25.0331.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503310-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu thay đổi báo cáo Bange kê Biên lai thu theo yêu cầu Bệnh viện Phụ Sản - YEUCAU - dh-issue- #160
- ✨:  ***Khi check Tiện ích sẽ tự động check Nhà Thuốc.*** ![](https://i.imgur.com/2kKMlHh.png)
- ✨:  ***Xử lý Bảng kê biên lai, tách phần Tiện ích ra khỏi Nhà thuốc.*** ![](https://i.imgur.com/qeZwA2S.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/160

## [v.3.25.0328.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503281-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Fees - Tính sai tiền BN phải trả - LOI - dh-issue- #198
***Chỉnh lại cách tính tiền stent2 bị sai khi có nhiều hơn stent2 trong lần chỉ định.*** ![](https://i.imgur.com/vm9i5S0.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/198

## [v.3.25.0328.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503280-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - FEES - Lập HĐĐT Ký hiệu HĐĐT và số HĐ chưa lấy theo loaibldv=1 - LOI - dh-issue- #188
- 🐛:  ***Chỉnh lại cách tính tiền stent2 bị sai khi có nhiều hơn stent2 trong lần chỉ định.*** ![](https://i.imgur.com/vm9i5S0.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/188

## [v.3.25.0327.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503270-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - FEES - Lập HĐĐT Ký hiệu HĐĐT và số HĐ chưa lấy theo loaibldv=1 - LOI - dh-issue- #188
- 🐛:  ***Hỗ trợ thêm chức năng cấu hình theo loaibldv đối với VNPT (hiện tại chưa hỗ trợ).*** ![](https://i.imgur.com/niUPgqX.png) ![](https://i.imgur.com/ehOnSNR.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/188

## [v.3.25.0324.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

- Bỏ toàn bộ thông tin về HDDT khi gửi chi phí BH chi trả
![](https://i.imgur.com/9LaN0Wm.png)

## [v.3.25.0321.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503210-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Fees thay đổi báo cáo Bảng kê biên lai thu theo yêu cầu Bệnh viện - YEUCAU - dh-issue- #104
- ✨:  ***Chuyển phần thu tiện ích sang chi phí dịch vụ.*** ![](https://i.imgur.com/fXFm5Eg.png)
- ✨: ***Chuyển chi phí tiện ích nhà thuốc cuối dòng lý do thu*** ![](https://i.imgur.com/KuU1C4M.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/104

## [v.3.25.0317.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

- Làm tròn thành tiền khi gửi chi tiết thuốc
![](https://i.imgur.com/JpBSAgs.png)

## [v.3.25.0315.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503150-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi: Fees không lấy được tiền bệnh nhân tự trả Stent2 - LOI - dh-issue- #155
- 🐛:  ***Xử lý tách lại riêng từng dòng để tính chi phí đúng với stent2, sau khi cấn trừ thuốc âm (bị tăng số lượng).*** ![](https://i.imgur.com/RWyJbdD.png)![](https://i.imgur.com/M6BroHK.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/155

## [v.3.25.0310.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503101-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG Tăng thêm delay vòng lặp fix lỗi giới hạn request khi gửi kèm danh mục
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/LX8yU2p.jpeg)

## [v.3.25.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG Tăng thêm delay vòng lặp fix lỗi giới hạn request
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2 

![](https://i.imgur.com/LX8yU2p.jpeg)

## [v.3.25.0305.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Thêm chức năng đồng bộ danh mục, hoàn thiện gửi phiếu thu hàng loạt
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/wmaRtdJ.png)

## [v.3.25.0303.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32503030-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: Phần mềm Printer và Fees không ẩn danh sách quyển Biên lai (gọi chung các quyển thu phí) đã ngưng sử dụng - LOI - dh-issue- #112
- 🐛:  ***Xử lý loại bỏ những quyển hóa đơn ngưng sử dụng (sudung=1).*** ![](https://i.imgur.com/8kM1fHF.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/112

## [v.3.25.0228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502280-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees Báo cáo theo dõi chi phí bệnh nhân nội trú (BV Tim Mạch CT) - LOI - dh-issue- #99
- 🐛:  ***Chỉnh lỗi tính sai tiền đối với bệnh nhân có stent2.***![](https://i.imgur.com/DCjkVx1.png)![](https://i.imgur.com/RFVZDhN.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/99

## [v.3.25.0227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502270-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Fees Báo cáo theo dõi chi phí bệnh nhân nội trú (BV Tim Mạch CT) - LOI - dh-issue- #99
- 🐛:  ***Chỉnh lỗi tính sai tiền đối với bệnh nhân có stent2.***![](https://i.imgur.com/DCjkVx1.png)![](https://i.imgur.com/RFVZDhN.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/99

## [v.3.25.0226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - gửi MisaAmis phiếu thu có miễn giảm theo tổng tiền, theo dịch vụ
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/s3PDUzt.png)
![](https://i.imgur.com/uHShtMr.png)

## [v.3.25.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502240-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - thu tiền toa bán lẽ nhà thuốc (BV Ô Môn) - LOI - dh-issue- #90
- 🐛:  ***Chỉnh lỗi lấy dữ liệu trường hợp bán lẻ.*** ![](https://i.imgur.com/N7443WK.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/90

## [v.3.25.0223.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502231-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Fees - Medicine bổ sung yêu cầu tách nguồn tiện ích BV Phụ Sản - YEUCAU - dh-issue- #67
- ✨:  ***Bổ sung chức năng ghi nhận phiếu thu Tiện ích trên chức năng thu tự do.*** ![](https://i.imgur.com/GSLSLtR.png) ![](https://i.imgur.com/ycok12O.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/67#issuecomment-2191

## [v.3.25.0223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees - Không gen được QR - (dh-issue/LOI/#80)
- 🐛: ***Bổ sung `OTH.Adapter.Pay.Cache` để lưu trữ giá trị khi gọi QR từ Momo, tránh trùng ID khi máy khác gọi vào Id này. Lưu kết quả gọi API tới Momo trên bảng pay.cache để sử dụng lại, xử lý trường hợp nhiều máy cùng trỏ tới một chứng từ, gây lỗi trùng QrID*** ![](https://i.imgur.com/jFm9k5k.png) ![](https://i.imgur.com/ESgsSAm.png) ![](https://i.imgur.com/XzU5jkk.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/80

## [v.3.25.0214.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Phụ Sản: Yêu cầu Báo cáo tổng hợp theo dịch vụ trên phần mềm Fees cho phép chọn nhiều loại chi phí tùy ý - (dh-issue/YEUCAU/#6)
- ✨: ***Bổ sung cấu trúc để chọn nhiều loại phí, xử trí theo tùy chọn nhiều loại chi phí, lỗi không chọn được nhiều loại chi phí***![](https://i.imgur.com/N2jd9sd.png) ![](https://i.imgur.com/sNObeTi.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/6

## [v.3.25.0214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Phụ Sản: Yêu cầu Báo cáo tổng hợp theo dịch vụ trên phần mềm Fees cho phép chọn nhiều loại chi phí tùy ý - (dh-issue/YEUCAU/#6)
- ✨: ***Bổ sung cấu trúc để chọn nhiều loại phí, xử trí theo tùy chọn nhiều loại chi phí***![](https://i.imgur.com/N2jd9sd.png) ![](https://i.imgur.com/sNObeTi.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/6

## [v.3.25.0213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Bảng kê ngoại trú - Tổng hợp - theo dịch vụ (BV Ô Môn) - (dh-issue/LOI/#72)
- 🐛: ***Chỉnh loại sai chi phí khi có trùng tên loại cận lâm sàng (xử trí theo mã loại)*** ![](https://i.imgur.com/qGIPQof.png)![](https://i.imgur.com/f1n6ucw.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/72

## [v.3.25.0211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - hỗ trợ option gửi dữ liệu cũ không lập hoá đơn điện tử theo ngày được cấu hình
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/BTyb1Nx.png)

## [v.3.25.0206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32502060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện kết nối QR (HD Bank) - BV Cù Lao Minh - (dh-issue/YEUCAU/#32)
- ✨: Bổ thanh PrivateCode: `thanhtoanqr`, ![](https://i.imgur.com/UpTWyVA.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/32

## [v.3.25.0122.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501222-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Tách nguồn quản lý thuốc BV Phụ sản
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/3

![](https://i.imgur.com/nEaZihG.png)

## [v.3.25.0122.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501221-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Tách nguồn quản lý thuốc BV Phụ sản 
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/3

![](https://i.imgur.com/m1qOSi2.png)

![](https://i.imgur.com/5kQ8KXd.png)

## [v.3.25.0122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501220-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Tách nguồn quản lý thuốc BV Phụ sản
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/45

![](https://i.imgur.com/m1qOSi2.png)
![](https://i.imgur.com/5kQ8KXd.png)

## [v.3.25.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: DUAN - Tách nguồn quản lý thuốc BV Phụ sản - (dh-issue/DUAN/#3)  ![](https://i.imgur.com/NwDBzIz.png) ![](https://i.imgur.com/KYpRfNF.png) ![](https://i.imgur.com/9HRBX0Q.png) ![](https://i.imgur.com/SGWL2iE.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/3

## [v.3.25.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Điều chỉnh điều kiện gửi thiếu BANT
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

- Phiếu thu
![](https://i.imgur.com/kuYQqtF.png)
![](https://i.imgur.com/qpPldzl.png)

- Thanh toán BHYT
![](https://i.imgur.com/giBqpiL.png)
![](https://i.imgur.com/Y426kDO.png)

## [v.3.25.0109.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501092-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Thêm tools gửi MISA AMIS đồng loạt Rebuild
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/ASWhyka.png)

![](https://i.imgur.com/DCuwN1a.png)

## [v.3.25.0109.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501091-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Thêm tools gửi MISA AMIS đồng loạt Rebuild
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/ASWhyka.png)

![](https://i.imgur.com/DCuwN1a.png)

## [v.3.25.0109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Thêm tools gửi MISA AMIS đồng loạt
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/405MEGa.png)

![](https://i.imgur.com/iXMqf0D.png)

## [v.3.25.0108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees Tính tiền BN CCT sai - (dh-issue/LOI/#3)
- 🐛: ***Loại bỏ chi phí chuyển viện khi trạng thái thẻ không được thanh chi phí vận chuyển khi tính phần trăm thu đồng chi trả.*** ![](https://i.imgur.com/zGrc3Am.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/3

## [v.3.25.0103.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501031-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Phụ Sản: Phiếu kết toán viện phí tính sai số tiền thu BHYT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/13

![](https://i.imgur.com/WEYRQKH.png)

## [v.3.25.0103.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Yêu cầu không lấy dịch vụ CLS lên phiếu xuất kho độc lập khi gửi phiếu thu bệnh nhân cùng chi trả
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/t9Kvt2J.png)
![](https://i.imgur.com/7reO9qH.png)

## [v.3.25.0102.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501021-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Không hiển thị được giá BHYT trên phiếu thu
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/16

![](https://i.imgur.com/1WC2uGb.png)

## [v.3.25.0102.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG -Bổ sung thêm chức năng ghi nhật ký gửi và thêm form báo cáo gửi Misa rebuild
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2
![](https://i.imgur.com/XAe1p01.png)

![](https://i.imgur.com/T5dh3Zr.png)

## [v.3.25.0101.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32501010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Bổ sung thêm chức năng ghi nhật ký gửi và thêm form báo cáo gửi Misa
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/XAe1p01.png)
![](https://i.imgur.com/T5dh3Zr.png)

## [v.3.24.1231.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412312-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412312-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412312-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Fix lỗi lấy thiếu giá trị ngày chứng từ
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

Lỗi
![](https://i.imgur.com/fldE3sP.png)
Đã fix
![](https://i.imgur.com/HUMySQw.png)

## [v.3.24.1231.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412311-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - chỉnh số chứng từ tham chiếu cho phiếu xuất kho riêng rebuild
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/wJmd5Kb.png)

![](https://i.imgur.com/5PVx6WJ.png)

![](https://i.imgur.com/J1eymir.png)

## [v.3.24.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - chỉnh số chứng từ tham chiếu cho phiếu xuất kho riêng
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/wJmd5Kb.png)
![](https://i.imgur.com/5PVx6WJ.png)
![](https://i.imgur.com/J1eymir.png)

## [v.3.24.1227.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412272-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412272-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412272-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1227.1]()
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu tích hợp với hệ thống MISA - PHÚC GIA KHANG : điều chỉnh loại danh mục cho cận lâm sàng
- ☑: https://github.com/dhhiswork/YeuCau/issues/65

![](https://i.imgur.com/bvqenJ9.png)

## [v.3.24.1226.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412265-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412265-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412265-NasDHSolutions.json)</sup></sup></sub>
- ☑: Kiểm tra

## [v.3.24.1226.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412264-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412264-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412264-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Yêu cầu tích hợp với hệ thống MISA - PHÚC GIA KHANG (Build lại hiển thị nút đồng bộ Misa)
- ☑: https://github.com/dhhiswork/YeuCau/issues/65

![](https://i.imgur.com/Q1kT1j6.png)

## [v.3.24.1226.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412263-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412263-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412263-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Yêu cầu tích hợp với hệ thống MISA - PHÚC GIA KHANG (Hiển thị nút Đồng bộ Misa)
- ☑: https://github.com/dhhiswork/YeuCau/issues/65

![](https://i.imgur.com/Q1kT1j6.png)

## [v.3.24.1226.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412262-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Yêu cầu tích hợp với hệ thống MISA - PHÚC GIA KHANG (Build lại hiển thị nút đồng bộ Misa)
- ☑: https://github.com/dhhiswork/YeuCau/issues/65

![](https://i.imgur.com/Q1kT1j6.png)

## [v.3.24.1226.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Yêu cầu tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://github.com/dhhiswork/YeuCau/issues/65

![](https://i.imgur.com/Q1kT1j6.png)

## [v.3.24.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Yêu cầu tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://github.com/dhhiswork/YeuCau/issues/65

![](https://i.imgur.com/SrEr9pc.png)
![](https://i.imgur.com/H0qyzl2.png)

## [v.3.24.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung giá trị mặc định cho hình thức thanh toán khi lập phiếu tạm ứng. ![](https://i.imgur.com/8EBOxZv.png)![](https://i.imgur.com/qhiWc74.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/56

## [v.3.24.1214.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hiển thị thêm phí Momo lên màn hình thông tin QR
- ✨: Bổ sung `qrUserFeeMomo` khi kết nối thanh toán QRCode với Momo, đây là số tiền phí khách hàng phải trả cho Momo khi đồng ý thanh toán. (`userFee` trong dữ liệu từ Momo trả về)
- ☑: https://github.com/dhhiswork/YeuCau/issues/49

## [v.3.24.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hiển thị thêm phí Momo lên màn hình thông tin QR
- ✨: Bổ sung `qrUserFeeMomo` khi kết nối thanh toán QRCode với Momo, đây là số tiền phí khách hàng phải trả cho Momo khi đồng ý thanh toán. (`userFee` trong dữ liệu từ Momo trả về)
- ☑: https://github.com/dhhiswork/YeuCau/issues/49

## [v.3.24.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412130-NasDHSolutions.json)</sup></sup></sub>
- ✨: 
- 🐛: Bảng kê bệnh nhân nợ viện phí tính sai cột BHYT, Bảng kê Theo dỗi chi phí điều trị tính sai tiền bệnh nhân nợ
- ☑: https://github.com/dhhiswork/Loi/issues/17

- Theo dỗi chi phí điều trị
![](https://i.imgur.com/aWEOIP0.png)

- Bảng kê bệnh nhân nợ
![](https://i.imgur.com/hbf00Qz.png)

## [v.3.24.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - không có mã QR trong thiết kế trang in phiếu tạm ứng
- ☑: https://github.com/dhhiswork/Loi/issues/11


![](https://i.imgur.com/6zMDOxX.png)
![](https://i.imgur.com/Hnk34QX.png)

## [v.3.24.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xử lý gọi hàm in hóa đơn điện tử có dấu tick ký số ![](https://i.imgur.com/dtwX7Hz.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/3

## [v.3.24.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32412030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật chức năng mở QRCODE đối với 92014, 60152
- ☑: https://github.com/dhhiswork/YeuCau/issues/2

## [v.3.24.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung QRID với độ dài 10, cập nhật chức năng expDate theo tài liệu VietinBank
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/22#issuecomment-2456106754

## [v.3.24.1125.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fees Bảng kê bệnh nhân nợ viện phí tính sai số tiền nợ khi bệnh nhân được miễn cùng tri trả
- ![](https://i.imgur.com/L6HJt7J.png) ![](https://i.imgur.com/3tphU5A.png) ![](https://i.imgur.com/Ks40qJP.png)
- ☑: https://github.com/dhhiswork/Loi/issues/17

## [v.3.24.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lệch tiền giữa Fees và bảng kê
- 🐛: Chỉnh lại cái cách làm tròn khi sử dụng tham số tienbntra_lamtron = 1, tính % thanh toán theo chi tiết và ***KHÔNG LÀM TRÒN***, khi tổng lại mới bắt đầu làm tròn. ![](https://i.imgur.com/584k9h2.png)
- ☑: https://github.com/dhhiswork/Loi/issues/29

## [v.3.24.1119.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411191-NasDHSolutions.json)</sup></sup></sub>
- ☑: https://github.com/dhhiswork/Loi/issues/11
- 🐛: Lỗi - không có mã QR trong thiết kế trang in phiếu tạm ứng. ![](https://i.imgur.com/yENn7i2.png)

## [v.3.24.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FFeesexe%2F32411190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **Lỗi - QR thể hiện sai số tiền của BN có cấn trừ tạm ứng**
- 🐛: Chỉnh lỗi không lấy đúng số tiền bệnh nhân phải nộp khi thể hiện QR
- ![](https://i.imgur.com/bJDj3Rt.png) ![](https://i.imgur.com/6q93fmz.png) ![](https://i.imgur.com/ig4Enmr.png) ![](https://i.imgur.com/CYLmbCl.png)
- ☑: https://github.com/dhhiswork/Loi/issues/2

## [v.3.24.1021.0]()
- ✨: **💼**: **_Yêu cầu - Bổ sung ghi chú cho mã QR_**
- ✨: Bổ sung tùy chọn thể hiện thêm thông tin khách hàng trên thanh toán QRs ![](https://i.imgur.com/Wj6ke6f.png) ![](https://i.imgur.com/PdmSavK.jpeg)
- ✨: QRData: `00020101021226240006970489011018002726855205140985303704540105802VN5912BVDKTPCANTHO6005HANOI62870112CTXWSQFFGFTA0312BVDKTPCANTHO05120124102115290712BVDKTPCANTHO0819029280 - Tran Van T6304D19C`
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/363

## [v.3.24.1017.0]()
- ✨: **💼**: **_Yêu cầu - Tích hơp Hóa đơn điện tử của VNPT loại MTT(Máy tính tiền) cho Phòng Khám Thiên Ân_**
- ✨: Xử trí riêng đối với VNPT.MTT không sử dụng CDData trên tất cả trường, mà xử lý thay đổi ký tự đặc biệt, tuân thủ qui tắc XML.
- ✨: Xử trí cách lấy Số hóa đơn theo mô tả: "OK:" + pattern + ";" + serial + "-" + fkey + "_" + invNumber + "_" + MCCQT cụ thể trường hợp a đưa : OK:1/002;C24MTT-39Q863DDGW3_25_M1-24-46968-00100000025 thì số hóa đơn sẽ là số 25
- ![](https://i.imgur.com/LgjuExo.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/625

## [v.3.24.1016.2]()
- 🐛: **💼**: **_Yêu cầu - Tích hơp Hóa đơn điện tử của VNPT loại MTT(Máy tính tiền) cho Phòng Khám Thiên Ân_**
- 🐛: Xử lý MMT (VNPT) ![](https://i.imgur.com/Bi8SeAo.png) `<Invoices>  <Inv>    <key>OSDHSLURJW</key>    <Invoice>      <CusCode>2020001989</CusCode>      <CusName><![CDATA[]]></CusName>      <CusAddress><![CDATA[Ấp Bắc 2, Xã Hòa Long, Thành phố Bà Rịa, Tỉnh Bà Rịa - Vũng Tàu]]></CusAddress>      <Buyer>Phạm Thị Lợi</Buyer>      <CusPhone />      <CusTaxCode />      <PaymentMethod>TM</PaymentMethod>      <KindOfService />      <Products>        <Product>          <ProdName>20,00%BHYT (Thuốc&amp;VTYT:197,722; Xét nghiệm:145,200; Công khám:30,100)</ProdName>          <ProdUnit>Lần</ProdUnit>          <ProdQuantity>1.0</ProdQuantity>          <ProdPrice>74603.0</ProdPrice>          <Amount>74603.0</Amount>          <Total>74603.0</Total>        </Product>      </Products>      <Total>74603.0</Total>      <DiscountAmount>0.0</DiscountAmount>      <VATRate>-1</VATRate>      <VATAmount>0.0</VATAmount>      <Amount>74603.0</Amount>      <AmountInWords>Bảy mươi bốn ngàn sáu trăm lẻ ba đồng chẵn</AmountInWords>      <Extra>OSDHSLURJW</Extra>      <ArisingDate>16/10/2024</ArisingDate>      <PaymentStatus>1</PaymentStatus>      <ResourceCode />      <GrossValue>74603</GrossValue>      <GrossValue0>0</GrossValue0>      <VatAmount0>0</VatAmount0>      <GrossValue5>0</GrossValue5>      <VatAmount5>0</VatAmount5>      <GrossValue8>0</GrossValue8>      <VatAmount8>0</VatAmount8>      <GrossValue10>0</GrossValue10>      <VatAmount10>0</VatAmount10>      <ComBankNo />      <CusBankNo />      <ComName>COMNAM</ComName>      <ComAddress>COMADDRESS</ComAddress>      <ComTaxCode>3502208409-001</ComTaxCode>    </Invoice>  </Inv></Invoices>`
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/625

## [v.3.24.1016.1]()
- ✨: **💼**: **_Yêu cầu - Hỗ trợ kiểm tra genQR có thời hạn_**
- ✨: Hỗ trợ thêm expDate khi genQR, truyền lại yyMMddHHmm ![](https://i.imgur.com/13rSPuw.png) ![](https://i.imgur.com/LibahNY.jpeg) 
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/359

## [v.3.24.1016.0]()
- ✨: **💼**: **_Yêu cầu - Hỗ trợ kiểm tra genQR có thời hạn_**
- ✨: Hỗ trợ thêm expDate khi genQR ![](https://i.imgur.com/LibahNY.jpeg)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/359

## [v.3.24.1014.0]()
- ✨: **💼**: **_Yêu cầu - Tích hơp Hóa đơn điện tử của VNPT loại MTT(Máy tính tiền) cho Phòng Khám Thiên Ân_**
- ✨: ***Bổ sung chức cấu hình sử dụng MTT*** ![](https://i.imgur.com/F1aKxt2.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/625

## [v.3.24.1009.0]()
- ✨: Bổ sung thời gian hết hạn của mã QR đối với Vietin, BIDV tùy theo cấu hình

## [v.3.24.1005.1]()
- ✨: **💼**: **_Dự án - Thanh toán QR - HD Bank_**
- ✨: Thay đổi cách thức truyền ***số tiền*** ***{{amount}}***, ***pay_id***: ***{{billNumber}}***
- ✨: Cấu hình thay đổi số tiền và pay_id trong json cấu hình ![](https://i.imgur.com/fUCJGJI.png) ![](https://i.imgur.com/XERlaL5.jpeg) ![](https://i.imgur.com/tmxnqEq.png)
- ☑: https://github.com/dh-hos/Du_An/issues/2

## [v.3.24.1005.0]()
- ✨: **💼**: **_Dự án - Thanh toán QR - HD Bank_**
- ✨: Bổ sung thanh toán QR đối với 92013, 92086 sử dụng chuẩn VietQR ![](https://i.imgur.com/ev5jWgj.jpeg)
- ☑: https://github.com/dh-hos/Du_An/issues/2

## [v.3.24.1003.0]()
- 🐛: **💼**: **_Lỗi - BC Bảng kê chênh lệch cls dịch vụ load sai số lượng cls (BV Thanh Bình)_**
- 🐛:Chỉnh lỗi không đúng số lượng khi chọn link trên lưới Bảng kê chênh lệch CLS - Dịch vụ ![](https://i.imgur.com/B05Wlhy.png) ![](https://i.imgur.com/HcrJIF9.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/201

## [v.3.24.1002.0]()
- 🐛: **💼**: **_Lỗi - Load thông tin bệnh nhân nội trú để thu tiền (BV Ô Môn)_**
- 🐛: Chỉnh lỗi khi chọn bệnh nhân ![](https://i.imgur.com/tTxRmpM.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/200

## [v.3.24.0930.0]()
- 🐛: **💼**: **_Lỗi - Chức năng Thu tự do không tìm kiếm được bệnh nhân (BV Phụ Sản)_**
- 🐛: Chỉnh lỗi không tìm kiếm được ![](https://i.imgur.com/ucwStGT.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/199

## [v.3.24.0921.0]()
- 🐛: **💼**: **_Lỗi - Fees thu tiền nhà thuốc toa bán lẽ bị âm tiền (BV Lấp Vò)_**
- 🐛: Chỉnh lỗi lấy sai số tiền (âm tiền) ![](https://i.imgur.com/NGswkHe.png) ![](https://i.imgur.com/C0Ek3Xm.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/197

## [v.3.24.0918.1]()
- ✨: **💼**: **_Yêu cầu - Bổ sung loại chi phí Không chịu thuế lên HĐĐT-Viettel_**
- ✨: Thêm chức năng cấu hình thuế suất với giá trị tùy chọn ![](https://i.imgur.com/B19dIVh.png)![](https://i.imgur.com/O6l0psK.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/195

## [v.3.24.0918.0]()
- 🐛: **💼**: **_Lỗi - Lập phiếu thu bệnh nhân báo lỗi (BV Tim Mạch CT)_**
- 🐛:Fix lỗi khi nhấn Thêm chứng từ ![](https://i.imgur.com/pVLBliR.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/196

## [v.3.24.0913.0]()
- ✨: **💼**: **_Yêu cầu - FEES - Triển khai thanh toán mã QR MOMO_**
- ✨: Thêm chức năng lưu cache QR theo qr_payId để tránh lập lại quá trình lấy QR nhiều lần, gây lỗi với hệ thống Momo ![](https://i.imgur.com/SkSwS2j.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/416

## [v.3.24.0911.0]()
- ✨: Hướng dẫn ẩn QRCODE khi không có QRData (chuỗi rỗng), mục đích người dùng không quét được khi QRData không hợp lệ
- ![](https://i.imgur.com/aAmpeQO.png) ![](https://i.imgur.com/i4Xc9w0.png)
- Script hỗ trợ ẩn QRCODE khi rỗng
```
// Sự kiện BeforePrint để kiểm tra và ẩn/hiển thị QRCode
private void HideIfEmpty_qrCodeControl_BeforePrint(object sender, System.Drawing.Printing.PrintEventArgs e)
{
    DevExpress.XtraReports.UI.XRBarCode qrCodeControl = sender as DevExpress.XtraReports.UI.XRBarCode
    // Kiểm tra nếu dữ liệu rỗng thì ẩn control
    if (string.IsNullOrEmpty(qrCodeControl.Text))
    {
        qrCodeControl.Visible = false; // Ẩn QRCode nếu không có dữ liệu
    }
    else
    {
        qrCodeControl.Visible = true; // Hiển thị QRCode nếu có dữ liệu
    }
}
```
- ✨: **💼**: **_Yêu cầu - FEES - Triển khai thanh toán mã QR MOMO_**
- ✨: Xử lý trả về chuỗi QRdata rỗng khi cấu hình không chính xác
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/416

## [v.3.24.0825.0]()
- ✨: Bổ sung trang thể hiện mã QR tự thiết kế (đăng nhập tài khoản admin sẽ hỏi trang thiết kế) đối với mã khách hàng không thuộc mẫu mặc định đã thiết kế riêng (**_92001,51214,70071,95006,92118_**)
![](https://i.imgur.com/13A5cXo.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/193
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/416

## [v.3.24.0824.1]()
- ✨: **💼**: **_Yêu cầu - Kiểm tra thông tin QR gửi cho Bank _**
- ✨: **💼**: **_Yêu cầu - FEES - Triển khai thanh toán mã QR MOMO_**
- ✨: Fix lỗi thiếu billNumber khi tạo QR khi in phiếu thu, tích hợp Momo, VietQR
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/193
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/416

## [v.3.24.0824.0]()
- ✨: **💼**: **_Yêu cầu - Kiểm tra thông tin QR gửi cho Bank _**
- ✨: Fix lỗi thiếu billNumber khi tạo QR khi in phiếu thu
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/193

## [v.3.24.0823.0]()
- ✨: **💼**: **_Yêu cầu - Kiểm tra thông tin QR gửi cho Bank _**
- ✨: Fix lỗi thiếu billNumber khi tạo QR
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/193

## [v.3.24.0821.2]()
- ✨: **Thực hiện**: **_Yêu cầu - BVĐK TPCT - Thực hiện thanh toán qua mã QR Viettinbank_**
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/265

## [v.3.24.0821.1]()
- ✨: Bổ sung XRptQRPayTTYTTPQuangNgai51014
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/264

## [v.3.24.0821.0]()
- ✨: **Thực hiện**: **_Yêu cầu - Phước Long BLI - Thực hiện thanh toán qua mã QR Viettinbank._**
- ✨: Thêm chức năng kiểm tra trạng thái thanh toán mã QR ![](https://i.imgur.com/ZXJiVH0.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/98

## [v.3.24.0820.0]()
- 🐛: **Chỉnh lỗi**: **_Yêu cầu - Phước Long BLI - Thực hiện thanh toán qua mã QR Viettinbank._**
- 🐛: Fix lỗi thiếu qrData trên phiếu tạm ứng ![](https://i.imgur.com/dt1WmIo.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/98

## [v.3.24.0817.1]()
- ✨: **Thực hiện**: **_Yêu cầu - Thanh toán QR Viettinbank tại BV Sản Nhi Trà Vinh_**
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/551

## [v.3.24.0817.0]()
- ✨: **Thực hiện**: **_Yêu cầu - Phước Long BLI - Thực hiện thanh toán qua mã QR Viettinbank._**
- ✨: Chỉnh sửa tiêu đề đối với màn hình thể hiện QRCode: ![](https://i.imgur.com/yAijRqe.png)
- ✨: Bổ sung para: qrData đối với phiếu tạm ứng (tamungtuin=1) ![](https://i.imgur.com/zS0ldY2.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/95

## [v.3.24.0813.1]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - PHÁT SINH LỖI KHI LẬP PHIẾU THU BỆNH NHÂN CÓ THUỐC NHÀ THUỐC_** ![](https://i.imgur.com/vtnY1MM.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/192

## [v.3.24.0813.0]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - PHÁT SINH LỖI KHI LẬP PHIẾU THU BỆNH NHÂN CÓ THUỐC NHÀ THUỐC_** ![](https://i.imgur.com/vtnY1MM.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/192

## [v.3.24.0803.0]()
- ✨: Yêu cầu - BV Phụ Sản: Yêu cầu bổ sung Tên đơn vị vào báo cáo Chi tiết chi phí nội bộ
- ![](https://i.imgur.com/2ZdUTcM.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/563

## [v.3.24.0802.0]()
- ✨: Yêu cầu - BV Phụ Sản: Yêu cầu bổ sung Tên đơn vị vào báo cáo Chi tiết chi phí nội bộ
- ![](https://i.imgur.com/2ZdUTcM.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/563

## [v.3.24.0801.0]()
- 🐛: Yêu cầu - Kiểm lỗi Fees trùng trong báo cáo Chi tiết theo dịch vụ
- ![](https://i.imgur.com/eg5ed2W.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/561

## [v.3.24.0704.0]()

- ✨: Yêu cầu thực hiện Theo mô tả - MÔ TẢ QUY TRÌNH TRẢ THUỐC/VTYT NGƯỜI BỆNH ĐIỀU TRỊ NỘI TRÚ
- Lấy thêm thông tin sohdx trên pshdxn để xử lý cấn trừ (lấy toàn bộ thông tin hóa đơn xuất, để áp cho hóa đơn trả, trừ số lượng và tiền)
- ![](https://i.imgur.com/gl8HMmF.png) ![](https://i.imgur.com/lGPu2tj.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/405

## [v.3.24.0626.0]()

- 🐛: Lỗi - Fees tính sai tiền cung chi trả đối với bệnh nhân đã có phiếu thu (BV Tâm Phúc)
![](https://i.imgur.com/SotusD3.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/188

## [v.3.24.0618.3]()
- ✨: DEVMODE

## [v.3.24.0612.0]()
- 🐛: Lỗi - Không thu được tiền đối với bệnh nhân có tổng có phát sinh cùng chi trả (trường hợp đã thu 1 phần)
![](https://i.imgur.com/9X2ifVD.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/174#issuecomment-2161981493

## [v.3.24.0611.0]()
- 🐛: Fix Lỗi - Không thu được tiền đối với bệnh nhân có tổng có phát sinh cùng chi trả (trường hợp đã thu 1 phần)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/174

## [v.3.24.0610.0]()
- ✨: Thực hiện chuyển phiếu Kết toán sang tự thiết kế (Yêu cầu - Đồng Tâm - Yêu cầu phiếu kết toán tại Fees chuyển khổ giấy A5)
![](https://i.imgur.com/BZ9vVlH.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/263

## [v.3.24.0607.1]()
- ✨: Test NAS

## [v.3.24.0607.0]()
- 🐛: Fix lỗi trường hợp thuốc trả và thuốc đánh toa khác chi phí miễn chi trả
- ![](https://i.imgur.com/MeBxYX1.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/163
- 📕: Xử lý kiểm tra nếu cphi_mienct của thuốc trả, không có trong thuốc đánh, thì xử lý giống thuốc đánh toa_

## [v.3.24.0606.0]()
- ✨: Kiểm tra nếu số thực thu nhỏ hơn 0, mà có bật tham số lapchungtu0dong = 1, sẽ gán lại giá trị 0
- 🐛: Lỗi - Không lập được phiếu thu 0 đồng (khi sử dụng tham số lapchungtu0dong = 1) bv lấp vò
- Do bệnh viện sử dụng chức năng tách hóa đơn, nên cũng phải tách 2 phần thành miễn giảm và thất thu để xử lý cho mỗi phiếu thu. Hướng dẫn video dưới đây.
- ![](https://i.imgur.com/oiWRBD6.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/178

## [v.3.24.0605.1]()
- ✨: Hỗ trợ kiểm tra Đã có phiếu thu sử dụng tiền tạm ứng của bệnh nhân thì không cho phép xóa phiếu này
- ![](https://i.imgur.com/OSbEZqV.png)
- 🐛: Hỗ trợ Lỗi Thu tiền nội trú thể hiện sai chi phí thu thêm 
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/140

## [v.3.24.0605.0]()
- 🐛: Fix lỗi không tính tiền lại khi xóa chi tiết CLS
- ![](https://i.imgur.com/XPMWjQ2.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/165

## [v.3.24.0602.1]()
- 🐛: Lỗi - Không hiển thị trang in đã được thiết kế.
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/179

## [v.3.24.0602.0]()
- 🐛: Lỗi - Nội dung thu bị trùng khi lập HDDT. (menu: Hóa đơn điện tử/Đồng bộ hóa đơn cuối ngày - Theo bệnh nhân)
- 🐛: Lỗi - Nút bỏ qua không có tác dụng
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/184

## [v.3.24.0601.2]()
- 🐛: Fix lỗi không tính lại thành tiền của phiếu thu
![](https://i.imgur.com/C86yIGH.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/165

## [v.3.24.0601.1]()
- 🐛: Xóa trạng thái selection row khi lấy lại dữ liệu mới
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/185

## [v.3.24.0601.0]()
- 🐛: Lỗi - Không chỉ định được những XN có chứa XN con
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/164

## [v.3.24.0531.1]()
- 🐛: Lỗi - Tính sai chi phí BN BANT thanh toán theo đợt có nhập giấy chứng nhận miễn (BV Ô Môn)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/170

## [v.3.24.0531.0]()
- 🐛: Kiểm tra trạng thái dữ liệu mới trước khi thực hiện lưu hoặc thêm nếu chưa nhấn lấy dữ liệu mới
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/166

## [v.3.24.0528.1]()
- ✨: Cập nhật Debug

## [v.3.24.0528.0]()
- 🐛: Fix xuống dòng địa chỉ trên phiếu thu
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/171

## [v.3.24.0527.1]()
- 🐛: Fix lỗi mất % lý do thu
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/183

## [v.3.24.0527.0]()
- 🐛: Fix lỗi mất % lý do thu
- 🐛: Fix xuống dòng địa chỉ trên phiếu thu
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/171
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/183

## [v.3.24.0525.0]()
- 🐛: Mở rộng text in địa chỉ trên phiếu thu
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/171

## [v.3.24.0524.0]()
- 🐛: Fix lỗi lập chi phí không phải nhà thuốc mà không cấn trừ tạm ứng
![](https://i.imgur.com/Bw6cVCm.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/358#issuecomment-2128329070

## [v.3.24.0523.0]()
- ✨: Fix lỗi không cấn trừ tạm ứng theo cấu hình
![](https://i.imgur.com/vLpGu7s.png)
![](https://i.imgur.com/QyoH8vf.png)
- 📕: Fix lỗi nút Thuốc NT không theo cấu hình
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/358

## [v.3.24.0522.0]()
- ✨: Thêm chức năng cho phép cấu hình sử dụng Cấn trừ tạm ứng khi thực hiện thu thuốc nhà thuốc (chức năng Thuốc NT trên form thu phí)
![](https://i.imgur.com/KpioPHQ.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/358

## [v.3.24.0521.1]()
- ✨: Bổ sung Logo đối với QRCode
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/95

## [v.3.24.0521.0]()
- ✨: Bổ sung Logo Vietin trên màn hình thể hiện QRCode
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/93

## [v.3.24.0520.0]()
- 📕: Xử lý gen QR theo thứ tự, nếu trong option coderun có sẽ lấy theo giá trị này, nếu rỗng sẽ lấy theo code cứng đã code trước
- 📕: Dữ liệu này sẽ được cập nhật từ cấu hình của webservices qrListener

## [v.3.24.0519.1]()
- ✨: Bổ sung QRCode BV Phước Long Bạc Liêu
- ☑: https://github.com/dh-hos/92001-qrcode-vietin

## [v.3.24.0519.0]()
- ✨: Bổ sung chức năng, khi màn hình có chiều cao từ 768 trở xuống sẽ rút gọn thông tin của bệnh nhân, và thêm chức năng [Mở rộng] để thể hiện những thông tin bị mất khi cần
![](https://i.imgur.com/OPshSmM.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/172

## [v.3.24.0518.0]()
- 🐛: Fix lỗi `Phiên bản :2024.05.18.151708PM
System.ArgumentException: Field must be specified in the group before adding it to the collection.
   at Janus.Data.JanusGroupCollectionBase.OnInsert(Int32 index, Object value)
   at Janus.Data.JanusCollectionBase.System.Collections.IList.Add(Object value)
   at Janus.Windows.GridEX.GridEXGroupCollection.Add(GridEXGroup group)
   at HosFees.ReportsV2.ReportForms.FrmBKThuChi.loadData()` 
![](https://i.imgur.com/6tM7xtY.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/162

## [v.3.24.0517.2]()
- 🐛: Fix lỗi khi chọn [Tạm ứng] ![image](https://i.imgur.com/309zyyK.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/182

## [v.3.24.0517.1]()
- 🐛: Fix lỗi lập phiếu thu khi có genQR, build lại để kiểm tra
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/181

## [v.3.24.0517.0]()
- 🐛: Fix lỗi lập phiếu thu khi có genQR, build lại để kiểm tra
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/181

## [v.3.24.0516.9]()
- 🐛: Fix Lỗi - Gen mã QR sai thông tin
- 🐛: Fix Lỗi - System.MissingMethodException: Method not found: 'Void OTH.PAY.ViettinBank.QRCode.ShowQR.ShowOnSecondScreenByQRPay  
![image](https://i.imgur.com/Z9DeYjy.png)
- ☑: https://github.com/dh-hos/dhg.hospitalfees/issues/181

##### [v3.23.1218.1]()

- 🐛: Lỗi bảng kê thu chi nội bộ (chi tiết) double chi phí (92118)

##### [v3.23.1208.1]()

- ✨: Bổ sung in chi tiết theo từng loại chi phí trên tab Chi tiết nội bộ (đây là mẫu tự thiết kế, đăng nhập bằng tài khoản admin để được phép thiết kế trang in này) ![Alt text](../MoTaThayDoi/HuongDan/BangKeBL-CPNoibo-0.png)
- ✨: Bổ sung cột tiền thanh toán không tiền mặt lên bảng kê biên lai nội bộ ![Alt text](../MoTaThayDoi/HuongDan/BangKeBL-CPNoibo-pay.png)

##### [v3.23.1201.1]()

- ✨: Thêm bảng kê chi tiết chi phí nội bộ theo CLS ![Alt text](../MoTaThayDoi/HuongDan/BangKeBL-CPNoibo.png)

##### [v3.23.1130.2]()

- 🐛: Chọn loại biên lai mặc định khi thêm chứng từ
- 🐛: Lỗi cảnh báo phiếu thu nội bộ không phù hợp (92118)

##### [v3.23.1130.1]()

- 🐛: Lỗi cảnh báo phiếu thu nội bộ không phù hợp (92118)

##### [v3.23.1020.1]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/57>
- 🐛: Yêu cầu - Lập hóa đơn điện tử chi tiết tại form Thu CLS tự do trên Fees

##### [v3.23.1016.4]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/126>
- ✨: Yêu cầu - Cấp license thêm mã đơn vị triển khai mới - BV Đa Khoa Tâm Minh Đức Tiền Giang

##### [v3.23.1016.3]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/126>
- ✨: Yêu cầu - Cấp license thêm mã đơn vị triển khai mới - BV Đa Khoa Tâm Minh Đức Tiền Giang

##### [v3.23.1016.2]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/126>
- ✨: Yêu cầu - Cấp license thêm mã đơn vị triển khai mới - BV Đa Khoa Tâm Minh Đức Tiền Giang 

##### [v3.23.1016.1]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/126>
- ✨: Yêu cầu - Cấp license thêm mã đơn vị triển khai mới - BV Đa Khoa Tâm Minh Đức Tiền Giang

##### [v3.23.0928.1]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/57>
- ✨: Thêm chức năng cho phép lập hóa đơn điện tử với chi tiết chi phí (nhiều dòng hàng hóa) không theo cấu hình tham số.![Alt text](../MoTaThayDoi/HuongDan/Hddt-ChiTiet-ChiPhi.png)
- ✨: Thực hiện: Yêu cầu - Lập hóa đơn điện tử chi tiết tại form Thu CLS tự do trên Fees.

##### [v3.23.0925.2]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/82>
- ✨: Thực hiện: Yêu cầu - Encode nội dung xóa hóa đơn Viettel. Bổ sung UrlEncode lý do khi thực hiện xóa hddt trên hệ thống Viettel.

##### [v3.23.0915.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/139>
- 🐛: Fix Lỗi - Đồng Tâm - Báo cáo viện phí > Chi tiết theo dịch vụ > tiền thuốc x2

##### [v3.23.0911.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/100>
- 🐛: Fix Lỗi - BV Sa Đéc: Thu phí 1đ bệnh nhân có chi phí nguồn khác

##### [v3.23.0910.3]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/127>
- 🐛: Fix Lỗi - Sai giới tính báo cáo tổng hợp - Viện phí thu tiền dịch vụ

##### [v3.23.0910.2]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/129>
- 🐛: Fix xóa hóa đơn tổng không xóa được chi tiết. Hướng xử lý kiểm tra nếu không có phiếu thu thì cảnh báo lấy lại dữ liệu trước khi xóa.

##### [v3.23.0910.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/130>
- 🐛: Fix tính sai chi stent2 đối với đối tượng thu phí trên bảng kê chi tiết và tổng hợp theo bệnh nhân

##### [v3.23.0908.1]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/67> 
- ✨: Điều chỉnh VATRateName = "KCT" đối với hóa đơn giá trị gia tăng hông có thuế
- ✨: Bổ sung chức năng đưa thông tin thuế suất khi đưa hddt MISA![Alt text](../MoTaThayDoi/HuongDan/Hddt-Misa-ThueSuat-01.png)![Alt text](../MoTaThayDoi/HuongDan/Hddt-Misa-ThueSuat-02.png)

##### [v3.23.0906.1]()

- #️⃣: <https://github.com/dh-hos/To_Lap_Trinh/issues/67>
- ✨: Bổ sung chức năng đưa thông tin thuế suất khi đưa hddt MISA![Alt text](../MoTaThayDoi/HuongDan/Hddt-Misa-ThueSuat-01.png)![Alt text](../MoTaThayDoi/HuongDan/Hddt-Misa-ThueSuat-02.png)

##### [v3.23.0824.1]()

- ✨: Bổ sung thanh toán Thẻ VietinBank (84006)

##### [v3.23.0817.1]()

- 🐛: Fix lỗi Bảng kê thu chi đối với phiếu thu nhà thuốc đối với bệnh viện Tim Mạch CT (92001)

##### [v3.23.0814.1]()

- 🐛: Fix lỗi bảng kê biên lai đối với phiếu thu nhà thuốc đối với bệnh viện Tim Mạch CT (92001) 

##### [v3.23.0810.1]()

- ✨: Bổ sung chức năng thanh toán QRCode đối với bệnh viện Tim Mạch CT (92001)

##### [v3.23.0807.2]()

- ✨: Thêm chức năng ký số thông qua USB khi kết nối Hddt MISA (Mỗi máy con phải có usb ký số kết nối trực tiếp khi lập hóa đơn) ![Alt text](../MoTaThayDoi/HuongDan/Hddt-Misa-KySoUSB.png)

##### [v3.23.0807.1]()

- ✨: Thêm chức năng ký số thông qua USB khi kết nối Hddt MISA (Mỗi máy con phải có usb ký số kết nối trực tiếp khi lập hóa đơn) ![Alt text](../MoTaThayDoi/HuongDan/Hddt-Misa-KySoUSB.png)

##### [v3.23.0623.1]()

- #️⃣: <https://github.com/dh-hos/Mo-ta-he-thong/issues/25>
- ✨: Cập nhật Lisence `92117`

##### [v3.23.0621.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitaladmin/issues/43>
- ✨: Cập nhật Lisence `77155`

##### [v3.23.0606.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitaladmin/issues/42#issuecomment-1578201157>
- ✨: Cập nhật Lisence `77156`

##### [v3.23.0531.1]()

- ✨: Cập nhật chức năng tính tiền dịch vụ và tiền thường khi có miễn giảm, hiện tại toàn bộ miễn giảm sẽ cấn trừ vào tiền thường, fix lại nếu tiền thường nhỏ hơn tiền miễn giảm sẽ cấn trừ thêm qua phần dịch vụ. 

##### [v3.23.0504.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/123>
- 🐛: Fix lỗi: Không in phiếu thu tự thiết kế.

##### [v3.23.0418.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/122>
- 🐛: Fix lỗi: Không in hoàn ứng được.

##### [v3.23.0412.2]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/121>
- 🐛: Fix lỗi: BC Bảng kê chi tiết theo bệnh nhân (Tổng hợp & nội trú) lệch tiền so với phiếu thu

##### [v3.23.0412.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hosptaltreatment/issues/65>
- #️⃣: <https://github.com/dh-hos/Mo-ta-he-thong/issues/22>
- ✨: Thực hiện - Ghi nhận MỨC HƯỞNG chi phí BHYT của người bệnh khi áp NGÀY MIỄN CÙNG CHI TRẢ theo thẻ BHYT và áp dụng cách tính khi có ngày kết thúc miễn chi trả.

##### [v3.23.0410.3]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/114>
- 🐛: Fix lỗi: Tạo HDDT cho phiếu thu đã xóa. Thực hiện kiểm tra những phiếu thu đã xóa sẽ không đồng bộ HĐĐT.

##### [v3.23.0410.2]()

- 🐛: Fix lỗi: Ghi nợ bệnh nhân có BANT theo đợt

##### [v3.23.0410.1]()

- #️⃣: <https://github.com/dh-hos/dhg.hospitalfees/issues/119>
- ✨: Thêm hình thức thanh toán trên bảng kê biên lai (để hỗ trợ lọc theo httt)

##### [v3.23.0308.3]()

-  âœ¨:
-  ðŸ›:
-  #ï¸âƒ£:

##### [v3.23.0308.2]()

-  âœ¨:
-  ðŸ›:
-  #ï¸âƒ£:

##### [v3.23.0308.1]()

-  âœ¨:
-  ðŸ›:
-  #ï¸âƒ£:

##### [v3.23.0109.2]()

-  âœ¨:
-  ðŸ›:
-  #ï¸âƒ£:

##### [v3.23.0109.1]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitaladmin/issues/27
-  ✨: Cập nhật bản quyền đối với Mã BV 87192; 87196

##### [v3.22.1226.1]()

-  #️⃣: https://github.com/dh-hos/Mo-ta-he-thong/issues/21
-  #️⃣: https://github.com/dh-hos/dhg.hospitaladmin/issues/25
-  ✨: Cập nhật bản quyền đối với Mã BV 92137; 77154

##### [v3.22.1202.1]()

-  🐛: Cấn trừ tiền tạm ứng khi thanh toán bằng máy POS
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/105

##### [v3.22.1201.3]()

-  ✨: Bổ sung control cho phép nhập hình thức thanh toán trên Form tạm ứng, và bảng kê tạm ứng thể hiện thêm cột hình thức thanh toán ![Alt text](../MoTaThayDoi/HuongDan/TamUng-HTTT-0.png) ![Alt text](../MoTaThayDoi/HuongDan/TamUng-HTTT-1.png)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/104

##### [v3.22.1201.2]()

-  ✨: Bổ sung cột thể hiện số tiền thanh toán qua POS trên bảng kê thu chi - tab Tổng hợp ![Alt text](../MoTaThayDoi/HuongDan/BangKeThuChi-TabTonghop-ThanhtoanPay.png)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/103

##### [v3.22.1201.1]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/102
-  🐛: Thể hiện số tiền tạm ứng ra tivi để thanh toán QR
-  🐛: Thể hiện đúng số tiền tạm ứng còn lại khi thể hiện QR ra tivi
-  ✨: Bổ sung nút in tự thiết kế trên form phiếu chi ![Alt text](../MoTaThayDoi/HuongDan/PhieuChi-InTuThietKe.png)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/101

##### [v3.22.1110.1]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/95
-  ✨: Hỗ trợ xử lý index đối với HĐĐT VAT (trong chi tiết hóa đơn)

##### [v3.22.1103.1]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/90
-  ✨: Bổ sung thêm tab Chi tiết theo biên lai - Lao Phổi ĐT đặc thù đối với mabvbh=87115, phần CPVC chưa đưa lên sẽ thấy theo kho CV, CV2, VTYT, lấy theo kho 03, Máu lấy theo kho 02, Oxy lấy theo Kho thuốc 01 và thuộc manhom=30, phần còn lại đưa tất cả vào thuốc (điều kiện kho chính là dmthuoc.kho).![Alt text](../MoTaThayDoi/HuongDan/BangKe-ChitietTheoBN-87115.png)

##### [v3.22.1029.4]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/82
-  🐛: Fix lỗi thể hiện check Loại Khách hàng (Công ty,D.nghiệp) trên phiếu thu tự do

##### [v3.22.1029.3]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/83
-  🐛: Fix lỗi không gửi dongia, soluong, dvt đối với trường hợp phiếu thu tự do khi gửi hddt (VAT)

##### [v3.22.1029.2]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/84
-  🐛: Nguyên nhân âm tiền do ảnh hưởng của xử lý cận lâm sàng thuộc ktcao => Bỏ xử lý theo ktcao trong bảng chidinhcls (Đã không còn phù hợp)

##### [v3.22.1029.1]()

-  ✨: ![](../MoTaThayDoi/HuongDan/Hddt-Ghi-nhat-ky-cau-hinh.png)
-  ✨: Nội dung thay đổi theo dạng json:
-  ✨: Bổ sung chức năng ghi nhật ký khi chỉnh thông tin cấu hình hóa đơn điện tử (tác vụ: Chỉnh cấu hình hóa đơn điện tử - HĐĐT) khi có thay đổi trên form cấu hình
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/86

##### [v3.22.1028.2]()

-  🐛: Fix chức năng đồng bộ hóa đơn điện tử cuối ngày theo cấu hình riêng cho nhà thuốc
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/87

##### [v3.22.1028.1]()

-  ✨: Bổ sung thêm chức năng lấy lại thông tin hóa đơn đã lập dựa vào Ikey với HDDT Softdream. Nếu lập lỗi, sẽ kiểm tra nếu Ikey đã tồn tại trên hệ thống thì lấy thông tin hóa đơn để cập nhật vào hệ thống.![](../MoTaThayDoi/HuongDan/Hddt-Softdream-LayLaiThongtinHoaDon-TheoIKey.png)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/88
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/85

##### [v3.22.1026.1]()

-  ✨: Bổ sung báo cáo thu tiền qua POS ![](../MoTaThayDoi/PAYs/POS-UNGBUOU-SACOMBANK/pay-pos-ungbuou-cauhinhhis-05.png)![](../MoTaThayDoi/PAYs/POS-UNGBUOU-SACOMBANK/pay-pos-ungbuou-cauhinhhis-06.png)![](../MoTaThayDoi/PAYs/POS-UNGBUOU-SACOMBANK/pay-pos-ungbuou-cauhinhhis-07.png)

##### [v3.22.1025.1]()

-  ✨: Bổ sung hình thức thanh toán trên Bảng kê biên lai đối với mã bệnh viện: `92086` - Ung Bướu Cần Thơ ![](../MoTaThayDoi/HuongDan/BangKeBL-ThemHinhThucThanhToan.png)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/89

##### [v3.22.1024.1]()

-  ✨: Bổ sung hình thức thanh toán trên Bảng kê biên lai đối với mã bệnh viện: `92086` - Ung Bướu Cần Thơ
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/89

##### [v3.22.1018.1]()

-  ✨: Thêm chức năng chọn chứng từ thể hiện QR-Code ra màn hình thứ 2 được kết nối với máy tính hiện tại

##### [v3.22.1012.1]()

-  ✨: [Hướng dẫn triển khai](../MoTaThayDoi/PAYs/POS-UNGBUOU-SACOMBANK/huong-dan.md)
-  ✨: Thêm chức năng kết nối thanh toán bằng máy POS Ung Bướu (Sacombank) [](<../MoTaThayDoi/PAYs/POS-UNGBUOU-SACOMBANK/INGENICO_ECR%20(Web_COM%20RS232)%20Generic%20Guide_V203_05Mar2018.pdf>)

##### [v3.22.1011.1]()

-  ✨: Thêm chức năng kết nối thanh toán bằng máy POS Ung Bướu (Sacombank)

##### [v3.22.0929.7]()

-  🐛: Fix lỗi thiếu thông tin phiếu thu khi sử dụng quét mã vạch tìm tên bệnh nhân và tự động in phiếu thu
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/72

##### [v3.22.0929.6]()

-  🐛: Fix lỗi thể hiện sai chi phí bệnh nhân khi chọn danh sách trên lưới bệnh nhân.
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/75

##### [v3.22.0929.5]()

-  ✨: Thêm chức năng cấu hình cho phép bắt buộc nhập Quyển và ký hiệu trên form Tạm ứng, hoàn ứng (Menu->Tiện ích->Cấu hình tham số) ![](../MoTaThayDoi/HuongDan/Fees-Option_quyenKyhieu-TU-HU.png)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/80

##### [v3.22.0929.4]()

-  🐛: Fix Bảng kê miễn giảm ngoại trú không lấy được dữ liệu
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/76

##### [v3.22.0929.3]()

-  🐛: Fix Thể hiện nhóm chi phí lại trên lưới CLS và thuốc (hạn chế cùng mã CLS hoặc thuốc, nhưng có thể chọn thu hay không trên phiếu thu). Lưu ý, những phiếu thu đã sai, phải xóa lập lại thì mới đúng chi phí lại.
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/69

##### [v3.22.0929.2]()

-  🐛: Fix Thao tác chỉnh phiếu thu phần chênh lệch BHYT (sau khi chỉnh không thể tính đúng % đồng chi trả toàn bộ chi phí bệnh nhân)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/68

##### [v3.22.0929.1]()

-  🐛: Fix lỗi Bảng kê tổng hợp theo dịch vụ load sai chi phí đối với chi phí thuộc Miễn chi trả và stent2
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/62

##### [v3.22.0928.1]()

-  ✨: Cập nhật bản quyền đối với Mã BV 87190 - BỆNH VIỆN DA LIỄU ĐỒNG THÁP
-  #️⃣: https://github.com/dh-hos/DH.HIS/issues/4

##### [v3.22.0922.14]()

-  ✨: Thay đổi mã kết nối với QRCode - Viettinbank

##### [v3.22.0922.13]()

-  ✨: Hỗ trợ thanh toán bằng QRCode - Viettinbank

##### [v3.22.0922.12]()

-  ✨: Hỗ trợ thanh toán bằng QRCode - Viettinbank

##### [v3.22.0922.6]()

-  ✨: Hỗ trợ thanh toán bằng QRCode - Viettinbank

##### [v3.22.0922.5]()

-  ✨: Hỗ trợ thanh toán bằng QRCode - Viettinbank

##### [v3.22.0922.4]()

-  âœ¨:
-  ðŸ›:
-  #ï¸âƒ£:

##### [v3.22.0922.3]()

-  âœ¨:
-  ðŸ›:
-  #ï¸âƒ£:

##### [v3.22.0922.2]()

-  ✨: Hỗ trợ thanh toán bằng QRCode - Viettinbank

##### [v3.22.0915.1]()

-  ✨: Bổ sung chức năng xóa hóa đơn điện tử đã thực hiện download từ cổng về (lần in hóa đơn kế tiếp sẽ download trực tiếp trên cổng lại)

##### [v3.22.0721.2]()

-  🐛: Fix lỗi xác định sai chi phí nhà thuốc đối với trường hợp bán lẻ (kho cấp phát không thuộc kho Nhà thuốc, nhưng vẫn ghi nhận chi phí nhà thuốc) [Những phiếu thu nào đã ghi nhận sai chi phí, muốn đúng phải xóa lập lại mới đúng chi phí lại]
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/59

##### [v3.22.0721.1]()

-  🐛: Bổ sung license mabvbh=77150
-  #️⃣: https://github.com/dh-hos/DH.HIS/issues/2

##### [v3.22.0720.1]()

-  🐛: Fix trường hợp lập phiếu thu không theo tham số phieuthubnchuaxv
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/55#issuecomment-1189693317

##### [v3.22.0719.2]()

-  🐛: Fees không tính được tiền của stent thứ 2 có số lượng lớn
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/58
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/55

##### [v3.22.0719.1]()

-  🐛: Fix Bảng kê biên lai thể hiện âm chi phí viện phí khi có chi phí thuộc nhà thuốc
-  ✨: Đổi tiêu đề trên bảng kê biên lai [Dịch vụ (viện phí)] => [Chi phí (viện phí)],[Dịch vụ (nhà thuốc)] => [Chi phí (nhà thuốc)]
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/57

##### [v3.22.0708.1]()

-  ✨: Áp dụng thêm tham số `vpnhathuoc`,`vpnhathuoc_khocp` đối với đối tượng BHYT và Trẻ em (lấy toàn bộ thông tin thuốc thuộc BHYT và thuốc Nhà thuốc theo cấu hình `vpnhathuoc_khocp`)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/54

##### [v3.22.0707.1]()

-  ✨: Mở chức năng Viện phí dành riêng cho nhà thuốc đối với BV Nhi Đồng (TP Cần Thơ - 92003)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/51

##### [v3.22.0706.1]()

-  🐛: In phiếu thu trên lưới chứng từ thu chi thiếu matracuu_hddt
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/53

##### [v3.22.0629.5]()

-  ✨: Bổ sung lý do khi xóa hddt của Viettel vào trường `reasonDelete`
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/52

##### [v3.22.0629.4]()

-  ✨: Yêu cầu trong nhật ký gửi Hóa đơn điện tử của VAT bổ sung thêm thời gian bắt đầu và kết thúc khi Lập hóa đơn điện tử.
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/50

##### [v3.22.0629.3]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/47
-  ✨: Bổ sung thêm chổ thu tự do cho nhập đầy đủ Đơn vị tính, đơn giá, số lượng, thành tiền. (Kết nối với Hddt: `VAT, VNPT`, `VIETTEL`, `MISA`, `EASYINVOICE`). Ghi chú: `Khi điều kiện để đưa thông tin số lượng, đơn giá lên cổng hóa đơn là: là phiếu thu tự do (loai='pttd') có đơn vị tính, số lượng và đơn giá lớn hơn 0.`

##### [v3.22.0629.2]()

-  #️⃣: Truyền thêm thông tin số tài khoản (phiếu thu) khi lập hóa đơn điện tử của VNPT. (đổi `ComBankNo` sang `CusBankNo`)
-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/46

##### [v3.22.0629.1]()

-  #️⃣: https://github.com/dh-hos/dhg.hospitalfees/issues/49
-  🐛: Bảng kê bệnh nhân nợ viện phí cũng hiển thị bệnh nhân còn nợ
-  🐛: Bệnh nhân có stent 2 đã thu hết chi phí nhưng bảng kết toán viện phí vẫn ghi nhận bệnh nhân còn nợ.
-  🐛: Fix Không đủ chổ trống ghi nhận số tiền trên bảng kết toán viện phí nên hiển thị số tiền ########

##### [v3.22.0623.1]()

-  ✨: Bổ sung theo dõi nội dung cập nhật module Fees [tại đây](https://github.com/dh-hos/dhg.hospitalfees/blob/main/Deploy_Tools/CHANGELOG.md)