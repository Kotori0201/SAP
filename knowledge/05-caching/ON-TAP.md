# 📝 Ôn tập · Caching (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Website tĩnh trên S3 phục vụ toàn cầu, bucket phải private, chỉ CloudFront truy cập. Chọn?

- A. S3 website endpoint public
- B. CloudFront + Origin Access Control + bucket policy
- C. S3 pre-signed URL
- D. S3 Transfer Acceleration

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 2.** ALB đứng sau CloudFront, yêu cầu ALB **không được expose ra Internet**. Chọn?

- A. ALB public + SG giới hạn IP
- B. CloudFront VPC Origins với ALB internal ở private subnet
- C. NLB
- D. Global Accelerator

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 3.** Phát hiện người dùng gọi thẳng DNS của ALB, bỏ qua CloudFront và WAF. ALB vẫn phải public. Cách ngăn? (chọn 2)

- A. CloudFront thêm custom header bí mật, ALB rule/WAF chỉ chấp nhận request có header đó
- B. SG của ALB chỉ cho phép managed prefix list origin-facing của CloudFront
- C. Bật Shield Standard
- D. Dùng sticky session

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 4.** Website tĩnh cần vẫn hoạt động khi region chứa bucket S3 gặp sự cố. Chọn?

- A. CloudFront Origin Group với 2 bucket ở 2 region + S3 CRR
- B. Tăng TTL
- C. Route 53 latency
- D. S3 Versioning

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 5.** Phim chỉ được phát hành ở một số quốc gia theo hợp đồng bản quyền. Chọn?

- A. WAF rate-based rule
- B. CloudFront geo restriction (allow list)
- C. Route 53 latency
- D. Signed URL

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** User chủ yếu ở Mỹ và châu Âu; muốn giảm chi phí CloudFront. Chọn?

- A. Price Class All
- B. Price Class 200
- C. Price Class 100
- D. Tắt cache

<details><summary>Đáp án</summary>

**C.**
</details>

---

**Câu 7.** Khóa học video có hàng trăm file, chỉ học viên đã trả phí mới xem được, muốn tận dụng cache. Chọn?

- A. S3 pre-signed URL cho từng file
- B. CloudFront Signed Cookies
- C. CloudFront Signed URL cho từng file
- D. Bucket policy theo IP

<details><summary>Đáp án</summary>

**B.** Nhiều file → signed cookies.
</details>

---

**Câu 8.** Cần thêm security header (HSTS, CSP) vào mọi response, hàng triệu request/giây, chi phí thấp nhất. Chọn?

- A. Lambda@Edge viewer response
- B. CloudFront Functions viewer response
- C. Lambda trên ALB
- D. API Gateway

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** Tại edge cần xác thực user bằng cách gọi endpoint OIDC của bên thứ 3. Chọn?

- A. CloudFront Functions
- B. Lambda@Edge
- C. WAF
- D. Signed URL

<details><summary>Đáp án</summary>

**B.** Cần truy cập mạng → Lambda@Edge.
</details>

---

**Câu 10.** User châu Âu cần được phục vụ từ bucket ở `eu-west-2` (có CRR từ `us-east-1`) trong cùng một distribution. Chọn?

- A. CloudFront Functions viewer request đổi origin
- B. Lambda@Edge origin request đổi origin theo header quốc gia
- C. Route 53 geolocation
- D. Origin group

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Có thể gắn CloudFront Functions và Lambda@Edge cùng vào **viewer request** của một cache behavior không?

- A. Có
- B. Không
- C. Chỉ khi dùng Node.js
- D. Chỉ với origin S3

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** Tỷ lệ cache hit thấp do query string có thứ tự tham số khác nhau và tham số tracking (utm_*). Cách cải thiện rẻ nhất?

- A. Giảm TTL
- B. CloudFront Functions chuẩn hóa cache key (sắp xếp, loại tham số thừa)
- C. Tăng số origin
- D. Lambda@Edge origin response

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 13.** Ứng dụng web nhiều instance sau ALB, user bị đăng xuất khi request rơi vào instance khác. Giải pháp stateless tốt nhất?

- A. Sticky session
- B. Lưu session trong ElastiCache (hoặc DynamoDB)
- C. Tăng instance size
- D. Instance Store

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Cache cần sẵn sàng cao với failover tự động Multi-AZ, sao lưu và khôi phục. Chọn?

- A. Memcached
- B. Redis/Valkey (ElastiCache)
- C. DAX
- D. CloudFront

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** Game cần bảng xếp hạng real-time hàng triệu người chơi. Chọn?

- A. DynamoDB scan
- B. ElastiCache Redis Sorted Sets
- C. Aurora ORDER BY
- D. Memcached

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** RDS quá tải do đọc nhiều; team chấp nhận sửa code ứng dụng để giảm tải mạnh nhất cho các truy vấn lặp lại. Chọn?

- A. ElastiCache lazy loading
- B. DAX
- C. Multi-AZ
- D. Tăng storage

<details><summary>Đáp án</summary>

**A.** DAX chỉ cho DynamoDB.
</details>

---

**Câu 17.** Đợt flash sale dự kiến 100.000 request/giây vào trang sản phẩm và lượng đơn hàng ghi đột biến vào RDS. Kiến trúc phù hợp? (chọn 2)

- A. CloudFront cache trang sản phẩm
- B. SQS làm buffer trước khi ghi đơn hàng vào RDS
- C. Tăng TTL Route 53
- D. Dùng Memcached làm database chính

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 18.** Upload hàng loạt vào S3 dùng SSE-KMS bị lỗi throttling. Nguyên nhân và cách khắc phục?

- A. Giới hạn S3 prefix; chia prefix
- B. Quota KMS; bật S3 Bucket Key hoặc tăng quota KMS
- C. Thiếu quyền IAM
- D. CloudFront cache

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Cần cấp quyền tải một file trong S3 cho người dùng trong 1 giờ, dùng quyền IAM của ứng dụng, không cần CloudFront. Chọn?

- A. CloudFront Signed URL
- B. S3 pre-signed URL
- C. Bucket public
- D. Signed cookies

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Dữ liệu sản phẩm thay đổi liên tục, cần đọc độ trễ thấp ở 2 region với dữ liệu gần real-time. CloudFront TTL gây dữ liệu cũ. Chọn?

- A. Giảm TTL về 0
- B. S3 Cross-Region Replication, đọc từ bucket gần nhất
- C. Price Class 100
- D. Lambda@Edge

<details><summary>Đáp án</summary>

**B.**
</details>
