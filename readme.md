# Vue Todo App

Proyek ini adalah aplikasi Todo sederhana yang menggunakan konsep **Vue.js sebagai library** langsung di file HTML. Dengan pendekatan ini, Vue digunakan untuk mengelola data dan interaksi UI tanpa proses build atau framework tambahan.

## Fitur

- Menambah, menghapus, dan menandai todo sebagai selesai
- Data todo tersimpan di memori browser (tidak ada backend)
- UI responsif dan mudah digunakan

## Konsep

Vue.js dapat digunakan sebagai library dengan menyisipkan CDN di file HTML. Semua logika dan template Vue ditulis langsung di dalam tag `<script>` dan elemen HTML, sehingga cocok untuk prototipe atau aplikasi kecil.

Contoh penggunaan Vue di HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Vue Todo App</title>
    <script src="https://cdn.jsdelivr.net/npm/vue@2"></script>
</head>
<body>
    <div id="app">
        <input v-model="newTodo" @keyup.enter="addTodo" placeholder="Tambah todo">
        <ul>
            <li v-for="todo in todos" :key="todo.id">
                <span :style="{ textDecoration: todo.done ? 'line-through' : 'none' }">{{ todo.text }}</span>
                <button @click="toggleTodo(todo)">Selesai</button>
                <button @click="removeTodo(todo)">Hapus</button>
            </li>
        </ul>
    </div>
    <script>
        new Vue({
            el: '#app',
            data: {
                newTodo: '',
                todos: []
            },
            methods: {
                addTodo() {
                    if (this.newTodo.trim()) {
                        this.todos.push({ id: Date.now(), text: this.newTodo, done: false });
                        this.newTodo = '';
                    }
                },
                toggleTodo(todo) {
                    todo.done = !todo.done;
                },
                removeTodo(todo) {
                    this.todos = this.todos.filter(t => t.id !== todo.id);
                }
            }
        });
    </script>
</body>
</html>
```

## Cara Menjalankan

1. Salin kode di atas ke file HTML.
2. Buka file HTML di browser.
3. Mulai gunakan aplikasi Todo berbasis Vue.js!

## Lisensi

Proyek ini menggunakan lisensi MIT.

@kangtatang