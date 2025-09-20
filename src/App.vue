<template>
  <div class="bg-white overflow-hidden">
    <!-- Header -->
    <header class="bg-black border-b border-gray-300 flex items-center justify-between px-8">
      <h1 class="text-xl font-bold text-white">Gestion des Articles</h1>

      <div class="auth-section">
        <!-- Login Form -->
        <div v-if="!isAuthenticated" class="flex items-center space-x-4">
          <input
              v-model="loginData.username"
              placeholder="Username"
              type="text"
              class="px-3 py-2 border border-gray-300 text-sm w-32"
          >
          <input
              v-model="loginData.password"
              placeholder="Password"
              type="password"
              class="px-3 py-2 border border-gray-300 text-sm w-32"
          >
          <button
              @click="login"
              class="px-4 py-2 bg-white text-black text-sm border border-gray-300 hover:bg-gray-100"
          >
            Se connecter
          </button>
        </div>

        <!-- User Info -->
        <div v-else class="flex items-center space-x-4 text-white">
          <span class="text-sm">{{ user.username }}</span>
          <button
              @click="logout"
              class="px-3 py-1 bg-white text-black text-sm border border-gray-300 hover:bg-gray-100"
          >
            Déconnexion
          </button>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <main v-if="isAuthenticated" class="h-full flex">
      <!-- Form Section - Left -->
      <section class="w-96 h-full bg-gray-50 border-r border-gray-300 p-6">
        <h2 class="text-lg font-bold text-black mb-6">
          {{ editingArticle ? 'Modifier' : 'Ajouter' }} un article
        </h2>

        <form @submit.prevent="submitArticle" class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-black mb-1">Nom</label>
            <input
                v-model="articleForm.nom"
                placeholder="Nom de l'article"
                required
                class="w-full px-3 py-2 border border-gray-300 text-sm"
            >
          </div>

          <div>
            <label class="block text-sm font-medium text-black mb-1">Prix</label>
            <input
                v-model.number="articleForm.prix"
                placeholder="0.00"
                type="number"
                step="0.01"
                required
                class="w-full px-3 py-2 border border-gray-300 text-sm"
            >
          </div>

          <div>
            <label class="block text-sm font-medium text-black mb-1">Description</label>
            <textarea
                v-model="articleForm.description"
                placeholder="Description"
                required
                rows="4"
                class="w-full px-3 py-2 border border-gray-300 text-sm resize-none"
            ></textarea>
          </div>

          <div>
            <label class="block text-sm font-medium text-black mb-1">Date de publication</label>
            <input
                v-model="articleForm.datePublication"
                type="datetime-local"
                required
                class="w-full px-3 py-2 border border-gray-300 text-sm"
            >
          </div>

          <div class="space-y-2 pt-4">
            <button
                type="submit"
                class="w-full px-4 py-2 bg-black text-white text-sm hover:bg-gray-800"
            >
              {{ editingArticle ? 'Modifier' : 'Ajouter' }}
            </button>
            <button
                v-if="editingArticle"
                type="button"
                @click="cancelEdit"
                class="w-full px-4 py-2 bg-white text-black text-sm border border-gray-300 hover:bg-gray-100"
            >
              Annuler
            </button>
          </div>
        </form>
      </section>

      <!-- Articles Section - Right -->
      <section class="flex-1 h-full overflow-hidden">
        <div class="h-full flex flex-col">
          <div class="h-16 bg-white border-b border-gray-300 flex items-center justify-between px-6">
            <h2 class="text-lg font-bold text-black">Liste des articles</h2>
            <span class="text-sm text-gray-600">{{ articles.length }} articles</span>
          </div>

          <div class="flex-1 overflow-y-auto p-6">
            {{ articles }}
            <!-- Loading State -->
            <div v-if="loading" class="flex items-center justify-center h-full">
              <span class="text-gray-600">Chargement...</span>
            </div>

            <!-- Empty State -->
            <div v-else-if="articles.length === 0" class="flex items-center justify-center h-full">
              <span class="text-gray-500">Aucun article</span>
            </div>

            <!-- Articles Grid -->
            <div v-else class="grid grid-cols-3 gap-6">
              <div
                  v-for="article in articles"
                  :key="article.id"
                  class="bg-white border border-gray-300 p-4"
              >
                <h3 class="text-base font-bold text-black mb-2">{{ article.nom }}</h3>
                <p class="text-sm text-gray-600 mb-3 h-12 overflow-hidden">{{ article.description }}</p>
                <p class="text-lg font-bold text-black mb-2">{{ article.prix }}€</p>
                <p class="text-xs text-gray-500 mb-4">{{ formatDate(article.datePublication) }}</p>

                <div class="flex space-x-2">
                  <button
                      @click="editArticle(article)"
                      class="flex-1 px-3 py-2 bg-black text-white text-xs hover:bg-gray-800"
                  >
                    Modifier
                  </button>
                  <button
                      @click="deleteArticle(article.id)"
                      class="flex-1 px-3 py-2 bg-white text-black text-xs border border-gray-300 hover:bg-gray-100"
                  >
                    Supprimer
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Messages -->
    <div v-if="message" :class="[
      'fixed top-4 right-4 px-4 py-2 border text-sm z-50',
      messageType === 'success' ? 'bg-white text-black border-gray-300' : 'bg-black text-white border-gray-700'
    ]">
      {{ message }}
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      isAuthenticated: false,
      user: null,
      token: null,
      loginData: {
        username: '',
        password: ''
      },
      articles: [],
      articleForm: {
        nom: '',
        description: '',
        prix: '',
        datePublication: ''
      },
      editingArticle: null,
      loading: false,
      message: '',
      messageType: 'success',
      apiBaseUrl: 'http://localhost:3000/api'
    }
  },
  mounted() {
    this.checkAuthentication()
  },
  methods: {
    checkAuthentication() {
      const token = localStorage.getItem('token')
      const user = localStorage.getItem('user')

      if (token && user) {
        this.token = token
        this.user = JSON.parse(user)
        this.isAuthenticated = true
        this.loadArticles()
      }
    },

    async login() {
      try {
        const response = await fetch(`${this.apiBaseUrl}/auth/login`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify(this.loginData)
        })

        const data = await response.json()

        if (response.ok) {
          this.token = data.token
          this.user = data.user
          this.isAuthenticated = true

          localStorage.setItem('token', data.token)
          localStorage.setItem('user', JSON.stringify(data.user))

          this.showMessage('Connexion réussie', 'success')
          await this.loadArticles()

          // Reset login form
          this.loginData.username = ''
          this.loginData.password = ''
        } else {
          this.showMessage(data.error || 'Erreur de connexion', 'error')
        }
      } catch (error) {
        this.showMessage('Erreur de connexion au serveur', 'error')
        console.error('Login error:', error)
      }
    },

    logout() {
      this.isAuthenticated = false
      this.user = null
      this.token = null
      this.articles = []

      localStorage.removeItem('token')
      localStorage.removeItem('user')

      this.showMessage('Déconnexion réussie', 'success')
    },

    loadArticles: async function () {
      this.loading = true
      try {
        const response = await fetch(`${this.apiBaseUrl}/articles`, {
          headers: {
            'Authorization': `Bearer ${this.token}`
          }
        })
        // console.log(await response.json())

        if (response.ok) {
          this.articles = await response.json()
        } else {
          this.showMessage('Erreur lors du chargement des articles', 'error')
        }
      } catch (error) {
        this.showMessage('Erreur de connexion au serveur', 'error')
        console.error('Load articles error:', error)
      } finally {
        this.loading = false
      }
    },

    async submitArticle() {
      try {
        const url = this.editingArticle
            ? `${this.apiBaseUrl}/articles/${this.editingArticle.id}`
            : `${this.apiBaseUrl}/articles`

        const method = this.editingArticle ? 'PUT' : 'POST'

        const response = await fetch(url, {
          method,
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${this.token}`
          },
          body: JSON.stringify(this.articleForm)
        })

        const data = await response.json()

        if (response.ok) {
          this.showMessage(
              this.editingArticle ? 'Article modifié avec succès' : 'Article créé avec succès',
              'success'
          )
          this.resetForm()
          this.loadArticles()
        } else {
          this.showMessage(data.error || 'Erreur lors de la sauvegarde', 'error')
        }
      } catch (error) {
        this.showMessage('Erreur de connexion au serveur', 'error')
        console.error('Submit article error:', error)
      }
    },

    editArticle(article) {
      this.editingArticle = article
      this.articleForm = {
        nom: article.nom,
        description: article.description,
        prix: article.prix,
        datePublication: this.formatDateForInput(article.datePublication)
      }
    },

    cancelEdit() {
      this.editingArticle = null
      this.resetForm()
    },

    async deleteArticle(id) {
      if (!confirm('Êtes-vous sûr de vouloir supprimer cet article ?')) {
        return
      }

      try {
        const response = await fetch(`${this.apiBaseUrl}/articles/${id}`, {
          method: 'DELETE',
          headers: {
            'Authorization': `Bearer ${this.token}`
          }
        })

        if (response.ok) {
          this.showMessage('Article supprimé avec succès', 'success')
          this.loadArticles()
        } else {
          const data = await response.json()
          this.showMessage(data.error || 'Erreur lors de la suppression', 'error')
        }
      } catch (error) {
        this.showMessage('Erreur de connexion au serveur', 'error')
        console.error('Delete article error:', error)
      }
    },

    resetForm() {
      this.articleForm = {
        nom: '',
        description: '',
        prix: '',
        datePublication: ''
      }
    },

    formatDate(dateString) {
      return new Date(dateString).toLocaleDateString('fr-FR', {
        year: 'numeric',
        month: 'long',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      })
    },

    formatDateForInput(dateString) {
      const date = new Date(dateString)
      return date.toISOString().slice(0, 16)
    },

    showMessage(text, type = 'success') {
      this.message = text
      this.messageType = type
      setTimeout(() => {
        this.message = ''
      }, 5000)
    }
  }
}
</script>