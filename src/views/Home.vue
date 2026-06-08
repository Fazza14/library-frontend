<template>
  <div class="app-container">
    
    <div class="action-header">
      <h2>Daftar Koleksi Perpustakaan</h2>
      <button class="btn-primary" @click="openCreateModal">+ Tambah Buku Baru</button>
    </div>

    <main class="content-container">
        <div class="table-responsive">
            <table class="library-table">
                <thead>
                    <tr>
                        <th>Id Book</th>
                        <th>Title</th>
                        <th>Author</th>
                        <th>Stock</th>
                        <th>Aksi</th>
                    </tr>
                </thead>

                <tbody>
                    <tr v-for="book in books" :key="book.idBook">
                        <td class="emphasis">{{ book.idBook }}</td>
                        <td>{{ book.title }}</td>
                        <td>{{ book.author }}</td>
                        <td>
                          <span :class="{'text-danger': book.stock === 0}">
                            {{ book.stock }}
                          </span>
                        </td>
                        <td class="action-buttons-cell">
                            <button 
                              class="btn-action-pinjam" 
                              @click="pinjamBuku(book)" 
                              :disabled="book.stock <= 0"
                              :style="book.stock <= 0 ? 'background-color: #ccc; cursor: not-allowed;' : ''"
                            >
                              Pinjam
                            </button>
                            
                            <button class="btn-action-update" @click="openUpdateModal(book)">
                              Update
                            </button>

                            <button class="btn-action-delete" @click="triggerDeleteWorkflow(book.idBook)">
                              Delete
                            </button>
                        </td>
                    </tr>

                    <tr v-if="loadingBook">
                        <td colspan="5" style="text-align: center; padding: 20px; color: #666;">Loading...</td>
                    </tr>
                    <tr v-if="!loadingBook && books.length === 0">
                        <td colspan="5" style="text-align: center; padding: 20px; color: #666;">Tidak ada data buku.</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </main>

    <div v-if="isPinjamOpen" class="modal-overlay" @click.self="closePinjam">
        <div class="modal-box">
            <h3>Pinjam Buku</h3>
            <p>Apakah anda ingin meminjam buku ini?</p>
            <div class="modal-details" v-if="selectedBook">
                <p><strong>Id Book:</strong> {{ selectedBook.idBook }}</p>
                <p><strong>Title:</strong> {{ selectedBook.title }}</p>
                <p><strong>Author:</strong> {{ selectedBook.author }}</p>
                <p><strong>Current Stock:</strong> {{ selectedBook.stock }}</p>
            </div>
            <div class="button-group">
                <button class="btn-confirm" @click="confirmPinjam" :disabled="submitting">
                  {{ submitting ? 'Proses...' : 'Ya' }}
                </button>
                <button class="btn-close" @click="closePinjam" :disabled="submitting">Tidak</button>
            </div>
        </div>
    </div>

    <div v-if="isCreateOpen" class="modal-overlay" @click.self="closeCreateModal">
        <div class="modal-box form-box">
            <h3>Tambah Buku & Stok</h3>
            <form @submit.prevent="confirmCreate">
              <div class="form-group">
                <label>ID Buku</label>
                <input type="number" v-model.number="formCreate.idBook" required />
              </div>
              <div class="form-group">
                <label>Judul Buku</label>
                <input type="text" v-model="formCreate.title" required />
              </div>
              <div class="form-group">
                <label>Penulis (Author)</label>
                <input type="text" v-model="formCreate.author" required />
              </div>
              <div class="form-group">
                <label>ID Stok</label>
                <input type="number" v-model.number="formCreate.idStock" required />
              </div>
              <div class="form-group">
                <label>Jumlah Stok Awal</label>
                <input type="number" v-model.number="formCreate.stock" min="0" required />
              </div>
              <div class="button-group">
                  <button type="submit" class="btn-confirm" :disabled="submitting">Simpan</button>
                  <button type="button" class="btn-close" @click="closeCreateModal">Batal</button>
              </div>
            </form>
        </div>
    </div>

    <div v-if="isUpdateOpen" class="modal-overlay" @click.self="closeUpdateModal">
        <div class="modal-box form-box">
            <h3>Update Buku & Stok</h3>
            <form @submit.prevent="confirmUpdate">
              <div class="form-group">
                <label>ID Buku (Read-Only)</label>
                <input type="number" v-model="formUpdate.idBook" disabled class="input-disabled"/>
              </div>
              <div class="form-group">
                <label>Judul Buku</label>
                <input type="text" v-model="formUpdate.title" required />
              </div>
              <div class="form-group">
                <label>Penulis (Author)</label>
                <input type="text" v-model="formUpdate.author" required />
              </div>
              <div class="form-group">
                <label>ID Stok (Read-Only)</label>
                <input type="number" v-model="formUpdate.idStock" disabled class="input-disabled"/>
              </div>
              <div class="form-group">
                <label>Jumlah Stok</label>
                <input type="number" v-model.number="formUpdate.stock" min="0" required />
              </div>
              <div class="button-group">
                  <button type="submit" class="btn-confirm" :disabled="submitting">Update</button>
                  <button type="button" class="btn-close" @click="closeUpdateModal">Batal</button>
              </div>
            </form>
        </div>
    </div>

    <div v-if="isDeleteOpen" class="modal-overlay" @click.self="closeDeleteModal">
        <div class="modal-box">
            <h3 style="color: #dc3545;">Konfirmasi Hapus</h3>
            <p>Apakah Anda yakin ingin menghapus data buku dan stok berikut secara permanen?</p>
            <div class="modal-details alert-danger-box" v-if="deletePreviewData">
                <p><strong>Id Book:</strong> {{ deletePreviewData.idBook }}</p>
                <p><strong>Title:</strong> {{ deletePreviewData.title }}</p>
                <p><strong>Author:</strong> {{ deletePreviewData.author }}</p>
                <p><strong>Id Stock:</strong> {{ deletePreviewData.idStock }}</p>
                <p><strong>Stock Tersisa:</strong> {{ deletePreviewData.stock }}</p>
            </div>
            <div class="button-group">
                <button class="btn-danger-confirm" @click="confirmDelete" :disabled="submitting">
                  {{ submitting ? 'Menghapus...' : 'Ya, Hapus Permanen' }}
                </button>
                <button class="btn-close" @click="closeDeleteModal" :disabled="submitting">Batal</button>
            </div>
        </div>
    </div>

  </div>
</template>

<script>
export default {
    name: 'HomePage',
    data() {
        return {
            books: [],
            loadingBook: false,
            submitting: false,
            
        
            isPinjamOpen: false,
            selectedBook: null,

           
            isCreateOpen: false,
            formCreate: { idBook: null, title: '', author: '', idStock: null, stock: 0 },

            
            isUpdateOpen: false,
            formUpdate: { idBook: null, title: '', author: '', idStock: null, stock: 0 },


            isDeleteOpen: false,
            deletePreviewData: null
        };
    },
    mounted() {
        this.fetchBooks();
    },
    methods: {
        getApiBase() {
            return import.meta.env.VITE_API_BASE_URL || 'http://localhost:8080';
        },

        
        async fetchBooks() {
            this.loadingBook = true;
            try {
                const response = await fetch(`${this.getApiBase()}/api/books/stock`);
                if (response.ok) {
                    const data = await response.json();
                    this.books = Array.isArray(data) ? data : [];
                } else {
                    console.error('Gagal mengambil data buku');
                }
            } catch (error) {
                console.error('Error fetching books:', error);
            } finally {
                this.loadingBook = false;
            }
        },

        
        pinjamBuku(book) {
            this.selectedBook = book;
            this.isPinjamOpen = true;
        },
        closePinjam() {
            this.isPinjamOpen = false;
            this.selectedBook = null;
        },
        async confirmPinjam() {
            if (!this.selectedBook || this.selectedBook.stock <= 0) return;
            this.submitting = true;
            try {
                const response = await fetch(`${this.getApiBase()}/api/book-stocks/reduce/${this.selectedBook.idBook}`, {
                    method: 'PUT',
                    headers: { 'Content-Type': 'application/json' }
                });
                if (response.ok) {
                    alert('Buku berhasil dipinjam!');
                    const targetBook = this.books.find(b => b.idBook === this.selectedBook.idBook);
                    if (targetBook) targetBook.stock -= 1;
                    this.closePinjam();
                } else {
                    alert('Gagal memproses peminjaman.');
                }
            } catch (error) {
                console.error(error);
                alert('Terjadi kesalahan koneksi sistem.');
            } finally {
                this.submitting = false;
            }
        },

        
        openCreateModal() {
            this.formCreate = { idBook: null, title: '', author: '', idStock: null, stock: 0 };
            this.isCreateOpen = true;
        },
        closeCreateModal() {
            this.isCreateOpen = false;
        },
        async confirmCreate() {
            this.submitting = true;
            try {
                const response = await fetch(`${this.getApiBase()}/api/books`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(this.formCreate)
                });
                const result = await response.json();
                if (response.ok) {
                    alert('Buku dan stok baru berhasil disimpan!');
                    this.fetchBooks(); // refresh list tabel data
                    this.closeCreateModal();
                } else {
                    alert(result.message || 'Gagal menyimpan data.');
                }
            } catch (error) {
                console.error(error);
                alert('Terjadi kesalahan koneksi sistem.');
            } finally {
                this.submitting = false;
            }
        },

        
        async openUpdateModal(book) {
            // Untuk mendapatkan ID Stock yang mau diupdate, kita fetch detail pra-delete/pra-update dari backend
            try {
                const response = await fetch(`${this.getApiBase()}/api/books/${book.idBook}`);
                if (response.ok) {
                    const detail = await response.json();
                    // Isi form update dengan data lengkap dari backend (termasuk ID Stock)
                    this.formUpdate = {
                        idBook: detail.idBook,
                        title: detail.title,
                        author: detail.author,
                        idStock: detail.idStock,
                        stock: detail.stock
                    };
                    this.isUpdateOpen = true;
                } else {
                    alert('Gagal mengambil informasi ID Stok Buku.');
                }
            } catch (error) {
                console.error(error);
            }
        },
        closeUpdateModal() {
            this.isUpdateOpen = false;
        },
        async confirmUpdate() {
            this.submitting = true;
            try {
                const response = await fetch(`${this.getApiBase()}/api/books`, {
                    method: 'PUT',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(this.formUpdate)
                });
                const result = await response.json();
                if (response.ok) {
                    alert('Data Buku dan Stok berhasil diupdate!');
                    this.fetchBooks(); // Refresh table
                    this.closeUpdateModal();
                } else {
                    alert(result.message || 'Gagal merubah data.');
                }
            } catch (error) {
                console.error(error);
                alert('Terjadi kesalahan pada sistem.');
            } finally {
                this.submitting = false;
            }
        },

        
        async triggerDeleteWorkflow(idBook) {
            try {
                
                const response = await fetch(`${this.getApiBase()}/api/books/${idBook}`);
                if (response.ok) {
                    this.deletePreviewData = await response.json();
                    this.isDeleteOpen = true; // Buka modal konfirmasi hapus data
                } else {
                    alert('Gagal mengambil data pratinjau penghapusan.');
                }
            } catch (error) {
                console.error(error);
                alert('Terjadi masalah jaringan.');
            }
        },
        closeDeleteModal() {
            this.isDeleteOpen = false;
            this.deletePreviewData = null;
        },
        async confirmDelete() {
            if (!this.deletePreviewData) return;
            this.submitting = true;
            try {
                
                const response = await fetch(`${this.getApiBase()}/api/books/${this.deletePreviewData.idBook}`, {
                    method: 'DELETE'
                });
                if (response.ok) {
                    alert('Data buku dan stok berhasil dibersihkan dari database.');
                    this.fetchBooks(); // Ambil ulang data terupdate
                    this.closeDeleteModal();
                } else {
                    alert('Gagal mengeksekusi penghapusan data.');
                }
            } catch (error) {
                console.error(error);
                alert('Kesalahan sistem saat menghapus.');
            } finally {
                this.submitting = false;
            }
        }
    }
}
</script>

<style scoped>
        .app-container {
            background-color: white;
            width: 100vw;
            height: 100vh;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        .action-header {
          display: flex;
          justify-content: space-between;
          align-items: center;
          padding: 15px 20px;
          background-color: #fff;
          border-bottom: 1px solid #e0e0e0;
        }

        .action-header h2 {
          margin: 0;
          font-family: system-ui, sans-serif;
          font-size: 18px;
          color: #2b4c7e;
        }

        .btn-primary {
          background-color: #2b4c7e;
          color: white;
          border: none;
          padding: 10px 16px;
          border-radius: 4px;
          cursor: pointer;
          font-weight: 600;
        }
        
        .content-container {
            flex: 1;
            padding: 20px;
            background-color: #f9f9fb;
            overflow-y: auto;
            overflow-x: hidden;
        }
        
        .table-responsive {
            width: 100%;
            overflow-x: auto;
            border: 1px solid #ccc;
            border-radius: 4px;
            background-color: white;
        }

        .library-table {
            width: 100%;
            border-collapse: collapse;
            font-family: system-ui, -apple-system, sans-serif;
            font-size: 13px;
            min-width: 1100px;
        }

        .library-table th {
            background: linear-gradient(to bottom, #f2f2f2, #dfdfdf);
            color: #2b4c7e;
            font-weight: 700;
            padding: 12px 10px;
            border-right: 1px solid #b8b8b8;
            border-bottom: 2px solid #b8b8b8;
            text-align: center;
        }

        .library-table td {
            padding: 12px 10px;
            border-right: 1px solid #e0e0e0;
            border-bottom: 1px solid #e0e0e0;
            text-align: center;
            color: #333;
            vertical-align: middle;
        }

        .library-table tbody tr:hover {
            background-color: #f4f7fa;
        }

        .text-danger {
            color: #dc3545;
            font-weight: bold;
        }

        .emphasis {
            font-weight: 600;
            color: #333;
        }

        .action-buttons-cell {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 8px;
        }

        .btn-action-pinjam, .btn-action-update, .btn-action-delete {
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
            font-weight: 500;
        }

        .btn-action-pinjam { background-color: #2b4c7e; }
        .btn-action-pinjam:hover:not(:disabled) { background-color: #1a3256; }

        .btn-action-update { background-color: #ffc107; color: #212529; }
        .btn-action-update:hover { background-color: #e0a800; }

        .btn-action-delete { background-color: #dc3545; }
        .btn-action-delete:hover { background-color: #bd2130; }

        /* MODAL CSS LAYOUT */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background-color: rgba(0, 0, 0, 0.5);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 999;
        } 

        .modal-box {
            background-color: white;
            padding: 20px;
            border-radius: 5px;
            width: 340px;
            text-align: center;
            font-family: system-ui, sans-serif;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .form-box {
          width: 400px;
          text-align: left;
        }

        .form-group {
          margin-bottom: 12px;
          display: flex;
          flex-direction: column;
          gap: 4px;
        }

        .form-group label {
          font-size: 12px;
          font-weight: bold;
          color: #555;
        }

        .form-group input {
          padding: 8px;
          border: 1px solid #ccc;
          border-radius: 4px;
          font-size: 13px;
        }

        .input-disabled {
          background-color: #e9ecef;
          cursor: not-allowed;
        }

        .modal-details {
            text-align: left;
            margin: 15px 0;
            background-color: #f8f9fa;
            padding: 12px;
            border-radius: 4px;
            border: 1px solid #eee;
        }

        .alert-danger-box {
          background-color: #fff5f5;
          border-color: #ffe3e3;
          color: #c92a2a;
        }

        .button-group {
            display: flex;
            justify-content: flex-end;
            gap: 12px;
            margin-top: 20px;
        }
            
        .btn-confirm, .btn-danger-confirm {
            color: white;
            border: none;
            padding: 8px 18px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 13px;
        }

        .btn-confirm { background-color: #2b4c7e; }
        .btn-confirm:hover:not(:disabled) { background-color: #1a3256; }

        .btn-danger-confirm { background-color: #dc3545; }
        .btn-danger-confirm:hover:not(:disabled) { background-color: #bd2130; }

        .btn-close {
            background-color: #ccc;
            color: #333;
            border: none;
            padding: 8px 18px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 13px;
        }

        button:disabled {
            opacity: 0.7;
            cursor: not-allowed;
        }
</style>