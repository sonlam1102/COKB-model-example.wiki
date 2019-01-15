# Mô hình tri thức các đối tượng tính toán (COKB)    
Viết bởi: Son Luu

### 1. Giới thiệu    
COKB (Computational Object Knowledge Base), là một mô hình biểu diễn tri thức dựa vào công nghệ Ontology kết hợp với lập trình tính toán hình thức (Symbolic) và công nghệ Hướng đối tượng (Object oriented). Mô hình này là một mô hình khá đầy đủ và mạnh, thích hợp cho nhiều miền tri thức khác nhau trên các lĩnh vực.          

Mô hình COKB là một bộ (tuple) gồm 6 thành phần được định nghĩa như sau:     
_**(C, H, R, Ops, Func, Rules)**_     

**C**: Tập hợp các đối tượng tính toán. Đây là thành phần then chốt trong mô hình COKB, có ý nghĩa quyết định khả năng biểu diễn tri thức của toàn bộ mô hình trên một lĩnh vực nhất định. Với mỗi đối tượng c trong C sẽ gồm 3 thành phần: _ (Attr, Fact, Rules) _, với Attr là tập các thuộc tính của đối tượng, Fact gồm các sự kiện vốn có trên đối tượng và Rules biểu diễn các luật NỘI TẠI bên trong đối tượng   
Ví dụ: trong miền tri thức Ma trận và hệ phương trình tuyến tính, chúng ta có các đối tượng: ma trận, ma trận vuông, ma trận khả nghịch, ....
Đối tượng A là ma trận vuông trong tập C sẽ gồm các thuộc tính: m - sống dòng; n - số cột; A[i][j] - giá trị của ma trận. Ma trận vuông bản thân sẽ có sự kiện: m = n
Do đó, Đối tượng A sẽ gồm: 
Attr = { A._K_, A.m, A.n } ( K = A[i][j] )
Fact = { A.m = A.n }
Rules = { }

**H**: Tập các quan hệ phân cấp. Các quan hệ này định nghĩa mối quan hệ phân cấp giữa các đối tượng với nhau gồm: Quan hệ IS-A, quan hệ HAS-A. Cần lưu ý, tập H chỉ chứa các quan hệ thuộc dạng đặc biệt là quan hệ phân cấp. Các quan hệ khác cần được định nghĩa trong tập R.     
Ví dụ: Một ma trận vuông cũng là một ma trận. 

**R**: Tập các quan hệ giữa các đối tượng và thuộc tính của chúng với nhau   
Ví dụ: Quan hệ bằng nhau giữa 2 ma trận   

**Ops**: Tập các toán tử trong miền tri thức. Một toán tử định nghĩa một ánh xạ 2 ngôi Ci x Ci à Ci, với Ci là một khái niệm trong tập C. Có thể coi toán tử ở đây là một dạng đặc biệt của Hàm  
Ví dụ: Toán tử + biểu diễn phép cộng (sum) hai ma trận 

**Funcs**: Tập các hàm trong miền tri thức. Một hàm được định nghĩa là một ánh xạ f: Ci à Ci, với Ci là một thành phần khái niệm trong tập khái niệm C.     
Ví dụ: hàm tìm Hạng (rank) của một ma trận 

**Rules**: Tập hợp các luật trong miền tri thức. Các luật ở đây thuộc dạng luật dẫn có dạng: **h(r) => g(r)**, với h(r) là các sự kiện phần giả thiết (hypothesis) và g(r) là các sự kiện phần kết luận hay mục tiêu (goal)  
Ví dụ: Luật xác định ma trận vuông: nếu 2 ma trận có số dòng bằng số cột thì đó là ma trận vuông
{ A: ma trận, A.m=A.n } => { A: Ma trận vuông }  

### 2. Các loại sự kiện trên COKB   
**Phương pháp Suy diễn tiến:** Suy diễn tiến (Forward Reasoning) Là phương pháp suy diễn hoạt động theo nguyên tắc dựa vào các sự kiện đã biết trước, sử dụng các luật mà phần giả thiết của luật khớp với các sự kiện đã cho trước, và tiếp tục như thế cho đến khi tìm ra kết quả mục tiêu hoặc không thể áp dụng luật nào khác 

Công việc then chốt của quá trình suy diễn tiến nêu trên chính là quá trình SO KHỚP (matching) các sự kiện. Đối với các miền tri thức đơn giản, các sự kiện có dạng ký tự (char), số (integer, float, double) hay chuỗi (string) thì việc so khớp 2 sự kiện không có gì khó khăn. Tuy nhiên, với các sự kiện phức tạp hơn như các biểu thức, việc so khớp theo cách truyền thống là không thể. Do đó, trên mô hình COKB đã phân loại ra 12 loại sự kiện như sau: 



