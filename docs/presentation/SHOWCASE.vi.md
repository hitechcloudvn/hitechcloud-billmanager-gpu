<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Cloud GPU cho BILLmanager"></p>

# Showcase: HiTechCloud Cloud GPU cho BILLmanager

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Module xử lý BILLmanager 6 đặt Cloud GPU của HiTechCloud theo biểu giá của bạn.

Tải về: [PowerPoint](hitechcloud-billmanager-gpu-vi.pptx) · [PDF](hitechcloud-billmanager-gpu-vi.pdf)

## Đưa GPU vào bảng giá của chính bạn

| Trước đây | Với dự án này |
| --- | --- |
| Nhân viên đặt GPU bằng tay sau khi khách trả tiền | open tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại chỉ trả hoá đơn còn mở, không đặt lần hai |
| Thao tác lỗi chỉ được biết khi khách phàn nàn | Lỗi được ghi vào thao tác; sau 10 lần thử thì mở task |

## Module xử lý làm được gì

<img src="images/features-vi.png" alt="Đặt đơn và trả tiền; Gắn biểu giá; Gia hạn đúng một lần mỗi kỳ; Đồng bộ trạng thái; Tạm ngưng thật; Lỗi thành task">

## Từ hoá đơn đã trả đến GPU chạy được

<img src="images/flow-vi.png" alt="Đơn đã trả tiền → Tra biểu giá → Đặt và trả tiền → Bàn giao GPU">

## install.sh chép những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| processing/pmhitechcloudgpu | Tệp chạy mà BILLmanager gọi cho từng lệnh |
| etc/xml/ | billmgr_mod_pmhitechcloudgpu.xml: mô tả module, form cấu hình, form biểu giá |
| lib/ + vendor/ | hitechcloud-billmanager-core và SDK PHP HiTechCloud |
| install.sh, uninstall.sh | Chép vào /usr/local/mgr5 và xoá cache XML, hoặc gỡ ra |
| Loại sản phẩm | hitechcloudgpu (nên dùng), hoặc loại chuẩn vds |

## Cài lên BILLmanager 6

1. Đối chiếu SHA256SUMS, giải nén, chạy install.sh bằng root
2. Thêm loại sản phẩm hitechcloudgpu
3. Thêm module xử lý, chọn OTE và kiểm tra kết nối
4. Tạo biểu giá và gắn mỗi biểu giá với một sản phẩm HiTechCloud

```bash
unzip hitechcloud-billmanager-gpu-vX.Y.Z.zip
sh hitechcloud-billmanager-gpu/install.sh

# list products, cycles and marked-up prices
export HITECHCLOUD_TOKEN=hbuat_...
cd /usr/local/mgr5/lib/hitechcloud-billmanager-gpu
vendor/bin/hitechcloud-billmanager-catalog \
  gpu --markup=1.2 --rounding=1000
```

## Cần kiểm tra trước khi bán

- **Chưa chạy trên BILLmanager thật.** Đã kiểm bằng mô phỏng BILLmanager và sandbox OTE. Hãy thử trên bản cài của bạn với OTE trước
- **Yêu cầu.** BILLmanager 6, php-cli 8.1+ có pdo_mysql, simplexml, dom, proc_open; token và số dư HiTechCloud
- **Chưa làm.** Nhập biểu giá, thống kê, đổi mật khẩu, đăng nhập control panel; thay đổi addon không được chuyển tiếp
- **OTE chưa mô phỏng máy ảo.** Lệnh tạm ngưng nhận 501 ote_not_simulated và được báo là lỗi; chưa kiểm trên production

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-billmanager-gpu-vi.pdf)
