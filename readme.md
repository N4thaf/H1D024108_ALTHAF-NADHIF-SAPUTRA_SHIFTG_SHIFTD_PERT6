Penjelasan Kode

1. Saat objek Perceptron dibuat, nilai learning rate dan max epoch disimpan. Semua bobot dan bias diset ke 0 karena belum ada informasi apapun yang dipelajari model.
2. Setiap input dikalikan dengan bobotnya masing-masing lalu dijumlahkan bersama bias. Hasil penjumlahan ini disebut y_in, yang merepresentasikan seberapa "kuat" sinyal yang masuk ke neuron.
3. Nilai y_in kemudian diaktivasi. Jika y_in ≥ 0 maka output = 1, jika y_in < 0 maka output = -1. Fungsi ini yang menentukan apakah neuron "aktif" atau tidak.
4.  Jika prediksi tidak sesuai target (error ≠ 0), bobot dan bias diperbarui menggunakan rumus Δw = α(t - y) × x. Jika prediksi sudah benar (error = 0), bobot tidak berubah.
5. Pelatihan berhenti jika Sum Square Error (SSE) = 0, artinya semua data sudah diprediksi dengan benar, atau jika sudah mencapai batas maksimal epoch.
6. Input diproses maju melewati hidden layer lalu ke output layer. Setiap layer menghitung y_in-nya masing-masing dan mengaktifkannya dengan fungsi tanh, menghasilkan nilai output akhir.
7. Error dihitung dari selisih target dan output, lalu dirambatkan mundur dari output layer ke hidden layer. Dari error tersebut dihitung nilai delta tiap layer, yang kemudian digunakan untuk memperbarui bobot dan bias agar error semakin kecil di epoch berikutnya.