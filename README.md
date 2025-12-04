1. pada file sources.list merupakan repo dari debian jila di file sources kalian error atau kosong, kalian bisa coba tambahkan kode repo tersebut
2. file db.domain dan db.192 merupakan penerapan konfigurasi dari file named.conf.local, jadi jika di file named.conf.local pada bagian file "/etc/bind/db.domain" di db.domain anda beri nama db.debian maka kalian juga harus membuat file dengan nama sesuai "/etc/bind/db.debian". dan untuk file db.192 untuk sementara ikuti saja.
3. Terapkan kode di dalam file db.domain dan db.192 ke file anda, jika hanya ingin menimpanya saja tidak apa - apa, asalkan sesuaikan dengan settingan konfigurasi anda seperti nama file db.domain isi - isiannya.

- Lalu setelah itu save dan lakukan restart service, #systemctl restart bind9

#Dan jika ingin menginstall bind9 ..
- kalian ketik apt update
- lalu apt upgrade
- lalu ketikan apt install -y bind9 dnsutils apache2
