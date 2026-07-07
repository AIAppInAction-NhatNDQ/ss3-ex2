# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## Nội dung Prompt sau khi tối ưu

```
Bạn là một Giảng viên Java giàu kinh nghiệm, chuyên giảng dạy trực quan và dễ hiểu.

Dưới đây là tài liệu về Garbage Collection trong Java:

[Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world).]

Yêu cầu:
1. Tóm tắt tài liệu trên thành một Bảng so sánh (Markdown Table) phân biệt rõ 2 vùng bộ nhớ: Young Generation và Old Generation theo các tiêu chí: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC, Tốc độ thực thi của GC.
2. Vẽ một sơ đồ ASCII đơn giản để trực quan hóa đường đi của một đối tượng từ khi khởi tạo bằng new cho tới khi được thăng cấp lên Old Generation.
3. Dùng tiếng Việt cho toàn bộ nội dung trả lời.
```

---

## Phản hồi từ AI sau khi chạy thử prompt tối ưu

### Bảng so sánh hai vùng bộ nhớ Heap

| Tiêu chí | Young Generation | Old Generation |
|---|---|---|
| **Các vùng con** | Eden Space, Survivor S0, Survivor S1 | Một vùng liên tục (không chia nhỏ) |
| **Loại đối tượng** | Đối tượng mới được tạo (`new`), sống ngắn | Đối tượng sống lâu, đã qua nhiều lần Minor GC |
| **Điều kiện kích hoạt GC** | Eden Space đầy -> Minor GC | Old Generation đầy -> Major/Full GC |
| **Tốc độ thực thi GC** | **Nhanh** (chỉ quét Young Gen, Stop-the-world ngắn) | **Chậm** (quét toàn bộ Heap, Stop-the-world dài) |

### Sơ đồ ASCII đường đi của một đối tượng

```
         +-----------+
         |  new obj  |  Khởi tạo bằng từ khóa new
         +-----+-----+
               |
               v
      +------------------+
      |   Eden Space     |
      | (cấp phát mới)   |
      +--------+---------+
               |
      (Eden đầy -> Minor GC)
               |
          Sống sót?
          /        \
        Có         Không
         |           |
         v           v
   +---------+   +---------+
   | Survivor |   |  Bị GC  |
   | S0 / S1  |   |  dọn dẹp |
   +----+----+   +---------+
        |
   (Đủ tuổi? - sau nhiều Minor GC)
     /        \
   Có         Không
    |           |
    v           v
+----------+  Quay lại
|   Old    |  Survivor
|Generation|  chờ lần sau
+----------+
    |
 (Old Gen đầy -> Full GC)
    |
    v
 Bị dọn dẹp nếu không còn tham chiếu
```

**Giải thích sơ đồ:** Đối tượng được `new` vào **Eden Space**. Khi Eden đầy, Minor GC chạy: đối tượng sống sót được chuyển sang **Survivor**. Sau nhiều lần sống sót (đạt ngưỡng tuổi), đối tượng được **thăng cấp (promoted)** lên **Old Generation**. Khi Old Gen đầy, **Full GC** chạy – dọn dẹp toàn bộ Heap, gây Stop-the-world lâu hơn.
