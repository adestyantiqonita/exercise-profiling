# Exercise Profiling

## Performance Testing Results (Before Optimization)

### Endpoint `/all-student`
#### JMeter GUI
![View Results Tree](images/jmeter_all_student_before_view_results_tree.png)
![View Results in Table](images/jmeter_all_student_before_view_results_table.png)
![Summary Report](images/jmeter_all_student_before_summary_report.png)
![Graph Results](images/jmeter_all_student_before_graph_results.png)

#### JMeter CLI
![CLI Result](images/jmeter_all_student_before_cli.png)

### Endpoint `/all-student-name`
#### JMeter GUI
![View Results Tree](images/jmeter_all_student_name_before_view_results_tree.png)
![View Results in Table](images/jmeter_all_student_name_before_view_results_table.png)
![Summary Report](images/jmeter_all_student_name_before_summary_report.png)
![Graph Results](images/jmeter_all_student_name_before_graph_results.png)

#### JMeter CLI
![CLI Result](images/jmeter_all_student_name_before_cli.png)

### Endpoint `/highest-gpa`
#### JMeter GUI
![View Results Tree](images/jmeter_highest_gpa_before_view_results_tree.png)
![View Results in Table](images/jmeter_highest_gpa_before_view_results_table.png)
![Summary Report](images/jmeter_highest_gpa_before_summary_report.png)
![Graph Results](images/jmeter_highest_gpa_before_graph_results.png)

#### JMeter CLI
![CLI Result](images/jmeter_highest_gpa_before_cli.png)

---

## Profiling Results (Before Optimization)
![Flame Graph Before](images/profiling_all_student_before_flame_graph.png)
![Method List Before](images/profiling_all_student_before_method_list.png)

---

## Performance Testing Results (After Optimization)

### Endpoint `/all-student`
#### JMeter GUI
![View Results Tree](images/jmeter_all_student_after_view_results_tree.png)
![View Results in Table](images/jmeter_all_student_after_view_results_table.png)
![Summary Report](images/jmeter_all_student_after_summary_report.png)
![Graph Results](images/jmeter_all_student_after_graph_results.png)

#### JMeter CLI
![CLI Result](images/jmeter_all_student_after_cli.png)

### Endpoint `/all-student-name`
#### JMeter GUI
![View Results Tree](images/jmeter_all_student_name_after_view_results_tree.png)
![View Results in Table](images/jmeter_all_student_name_after_view_results_table.png)
![Summary Report](images/jmeter_all_student_name_after_summary_report.png)
![Graph Results](images/jmeter_all_student_name_after_graph_results.png)

#### JMeter CLI
![CLI Result](images/jmeter_all_student_name_after_cli.png)

### Endpoint `/highest-gpa`
#### JMeter GUI
![View Results Tree](images/jmeter_highest_gpa_after_view_results_tree.png)
![View Results in Table](images/jmeter_highest_gpa_after_view_results_table.png)
![Summary Report](images/jmeter_highest_gpa_after_summary_report.png)
![Graph Results](images/jmeter_highest_gpa_after_graph_results.png)

#### JMeter CLI
![CLI Result](images/jmeter_highest_gpa_after_cli.png)

---

## Profiling Results (After Optimization)
![Flame Graph After](images/profiling_all_student_after_flame_graph.png)
![Method List After](images/profiling_all_student_after_method_list.png)

---

## Reflection

### 1. JMeter vs IntelliJ Profiler

JMeter digunakan untuk performance testing dari sisi eksternal (user perspective), seperti response time, throughput, dan error rate.

Sementara itu, IntelliJ Profiler digunakan untuk melihat perilaku internal aplikasi, seperti penggunaan CPU dan memory per method.

Jadi, JMeter menunjukkan *bahwa* ada masalah performa, sedangkan Profiler membantu menemukan *di mana* masalah tersebut terjadi di dalam kode.

---

### 2. Peran Profiling

Profiling membantu mengidentifikasi bottleneck secara spesifik.

Dalam kasus ini, `getAllStudentsWithCourses()` menjadi titik lemah dengan konsumsi CPU yang sangat besar. Dari Flame Graph terlihat bahwa hal ini disebabkan oleh N+1 query problem, di mana setiap student memicu query terpisah untuk mengambil course.

Tanpa profiling, masalah ini sulit dideteksi secara langsung.

---

### 3. Efektivitas IntelliJ Profiler

IntelliJ Profiler sangat efektif karena:
- Menunjukkan method yang paling berat secara jelas
- Visualisasi Flame Graph mempermudah analisis
- Terintegrasi langsung dengan IDE

Dari situ, bottleneck bisa diidentifikasi dengan cepat dan lebih terarah.

---

### 4. Tantangan & Solusi

Beberapa tantangan yang muncul:
- Setup environment (PostgreSQL dan konfigurasi)
- Hasil profiling awal belum stabil (JIT warmup)
- Sulit membedakan library vs kode sendiri

Solusinya:
- Debug konfigurasi secara bertahap
- Mengabaikan run pertama dan melakukan repeat test
- Fokus pada package aplikasi (`com.advpro`)

---

### 5. Manfaat IntelliJ Profiler

Manfaat utama:
- Identifikasi bottleneck secara presisi
- Visualisasi call hierarchy melalui Flame Graph
- Navigasi langsung ke source code
- Bisa digunakan saat aplikasi berjalan

Jadi, proses optimasi jadi lebih terarah dan berbasis data.

---

### 6. Perbedaan Hasil JMeter vs Profiler

Jika hasil tidak konsisten:
- Pastikan kondisi testing sama
- Perhatikan overhead dari profiler
- Ingat bahwa JMeter mengukur end-to-end (termasuk network), sedangkan profiler fokus ke CPU time

Karena itu, perlu beberapa kali pengujian untuk hasil yang lebih stabil.

---

### 7. Strategi Optimasi

Optimasi yang dilakukan:
- Menghilangkan N+1 query dengan `findAll()`
- Mengganti loop manual dengan query `findTopByOrderByGpaDesc()`
- Menggunakan `String.join()` untuk efisiensi string

Untuk validasi:
- Mengecek ulang response tiap endpoint
- Menjalankan ulang JMeter untuk memastikan peningkatan performa (>20%)

Dari situ bisa disimpulkan bahwa optimasi dilakukan tanpa mengorbankan correctness aplikasi.