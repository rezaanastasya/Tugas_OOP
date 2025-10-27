# Tugas_OOP_cewek
# Kelas dasar untuk produk kosmetik
class ProdukKosmetik(object):
    nama_produk = None
    merek = None

    # Konstruktor untuk inisialisasi nama produk dan merek
    def __init__(self, nama_produk, merek):
        self.nama_produk = nama_produk
        self.merek = merek

    # Metode untuk menampilkan informasi produk
    def info_produk(self):
        print(f'{self.nama_produk} dari merek {self.merek}')

# Kelas turunan yang mewakili produk kosmetik yang populer di kalangan milenial
class KosmetikMilenial(ProdukKosmetik):
    influencer = None
    review_online = None

    # Konstruktor yang memanggil konstruktor dari kelas induk
    def __init__(self, nama_produk, merek):
        super().__init__(nama_produk, merek)

    # Metode override untuk menampilkan info produk dengan gaya milenial
    def info_produk(self):
        print(f'{self.nama_produk} dari merek {self.merek} (favorit milenial)')

    # Metode untuk menetapkan siapa influencer yang mempromosikan produk
    def set_influencer(self, influencer):
        self.influencer = influencer

    # Metode untuk menetapkan review online dari produk
    def set_review(self, review_online):
        self.review_online = review_online

# Contoh penggunaan kelas KosmetikMilenial
lipstik = KosmetikMilenial('Lipstik Matte', 'GlowUp')
lipstik.set_influencer('BeautyByNia')         # Menetapkan influencer
lipstik.set_review('4.8/5 di Shopee')         # Menetapkan review online

# Menampilkan informasi produk dan tambahan milenial
lipstik.info_produk()
print(f'Dipromosikan oleh: {lipstik.influencer}')
print(f'Review online: {lipstik.review_online}')
