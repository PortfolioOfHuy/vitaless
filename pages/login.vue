<template>
    <div class="login-page">
        <div class="login-container">
            <div class="login-left">
                <div class="login-content">
                    <div class="logo-section">
                        <img src="~/assets/images/Vitales_photos/Vitales_logo.png" alt="Vitales Logo" class="logo">
                        <h1>Vitales Dashboard</h1>
                        <p>CMS & AI Email Marketing Platform</p>
                    </div>
                    
                    <div class="features">
                        <div class="feature-item">
                            <i class="fas fa-cogs"></i>
                            <span>Content Management System</span>
                        </div>
                        <div class="feature-item">
                            <i class="fas fa-robot"></i>
                            <span>AI Email Marketing</span>
                        </div>
                        <div class="feature-item">
                            <i class="fas fa-chart-line"></i>
                            <span>Analytics Dashboard</span>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="login-right">
                <div class="login-form-container">
                    <div class="login-header">
                        <h2>Welkom terug</h2>
                        <p>Log in op je Vitales dashboard</p>
                    </div>
                    
                    <form @submit.prevent="handleLogin" class="login-form">
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input 
                                type="email" 
                                id="email" 
                                v-model="email" 
                                placeholder="voer je email in"
                                required
                            >
                        </div>
                        
                        <div class="form-group">
                            <label for="password">Wachtwoord</label>
                            <div class="password-input">
                                <input 
                                    :type="showPassword ? 'text' : 'password'" 
                                    id="password" 
                                    v-model="password" 
                                    placeholder="voer je wachtwoord in"
                                    required
                                >
                                <button 
                                    type="button" 
                                    @click="togglePassword"
                                    class="password-toggle"
                                >
                                    <i :class="showPassword ? 'fas fa-eye-slash' : 'fas fa-eye'"></i>
                                </button>
                            </div>
                        </div>
                        
                        <div class="form-options">
                            <label class="checkbox-container">
                                <input type="checkbox" v-model="rememberMe">
                                <span class="checkmark"></span>
                                Onthoud mij
                            </label>
                            <a href="#" class="forgot-password">Wachtwoord vergeten?</a>
                        </div>
                        
                        <button type="submit" class="login-btn" :disabled="loading">
                            <span v-if="loading">Inloggen...</span>
                            <span v-else>Inloggen</span>
                        </button>
                    </form>
                    
                    <div class="login-footer">
                        <p>Nog geen account? <a href="#" @click="showRegister = true">Registreer hier</a></p>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- Register Modal -->
        <div v-if="showRegister" class="modal-overlay" @click="showRegister = false">
            <div class="modal-content" @click.stop>
                <div class="modal-header">
                    <h3>Account Registreren</h3>
                    <button @click="showRegister = false" class="close-btn">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
                
                <form @submit.prevent="handleRegister" class="register-form">
                    <div class="form-group">
                        <label for="reg-name">Naam</label>
                        <input 
                            type="text" 
                            id="reg-name" 
                            v-model="registerData.name" 
                            placeholder="voer je volledige naam in"
                            required
                        >
                    </div>
                    
                    <div class="form-group">
                        <label for="reg-email">Email</label>
                        <input 
                            type="email" 
                            id="reg-email" 
                            v-model="registerData.email" 
                            placeholder="voer je email in"
                            required
                        >
                    </div>
                    
                    <div class="form-group">
                        <label for="reg-password">Wachtwoord</label>
                        <input 
                            type="password" 
                            id="reg-password" 
                            v-model="registerData.password" 
                            placeholder="minimaal 8 karakters"
                            required
                        >
                    </div>
                    
                    <div class="form-group">
                        <label for="reg-confirm">Bevestig Wachtwoord</label>
                        <input 
                            type="password" 
                            id="reg-confirm" 
                            v-model="registerData.confirmPassword" 
                            placeholder="bevestig je wachtwoord"
                            required
                        >
                    </div>
                    
                    <button type="submit" class="register-btn" :disabled="loading">
                        <span v-if="loading">Registreren...</span>
                        <span v-else>Account Aanmaken</span>
                    </button>
                </form>
            </div>
        </div>
    </div>
</template>

<script setup>
useHead({
    title: 'Vitales Dashboard - Login'
});

const email = ref('')
const password = ref('')
const showPassword = ref(false)
const rememberMe = ref(false)
const loading = ref(false)
const showRegister = ref(false)

const registerData = ref({
    name: '',
    email: '',
    password: '',
    confirmPassword: ''
})

const togglePassword = () => {
    showPassword.value = !showPassword.value
}

const handleLogin = async () => {
    loading.value = true
    
    try {
        // Simulate API call
        await new Promise(resolve => setTimeout(resolve, 1500))
        
        // Here you would typically make an API call to authenticate
        console.log('Login attempt:', { email: email.value, password: password.value })
        
        // Redirect to dashboard after successful login
        // await navigateTo('/dashboard')
        
    } catch (error) {
        console.error('Login failed:', error)
    } finally {
        loading.value = false
    }
}

const handleRegister = async () => {
    loading.value = true
    
    try {
        // Validate passwords match
        if (registerData.value.password !== registerData.value.confirmPassword) {
            alert('Wachtwoorden komen niet overeen')
            return
        }
        
        // Simulate API call
        await new Promise(resolve => setTimeout(resolve, 1500))
        
        console.log('Register attempt:', registerData.value)
        
        // Close modal and show success message
        showRegister.value = false
        alert('Account succesvol aangemaakt! Je kunt nu inloggen.')
        
    } catch (error) {
        console.error('Registration failed:', error)
    } finally {
        loading.value = false
    }
}
</script>

<style scoped>
.login-page {
    min-height: 100vh;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
}

.login-container {
    background: white;
    border-radius: 20px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
    display: flex;
    max-width: 1000px;
    width: 100%;
    overflow: hidden;
}

.login-left {
    flex: 1;
    background: linear-gradient(135deg, #5b8c81 0%, #4a7c59 100%);
    color: white;
    padding: 60px 40px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.login-content {
    text-align: center;
}

.logo-section {
    margin-bottom: 40px;
}

.logo {
    width: 80px;
    height: 80px;
    margin-bottom: 20px;
    border-radius: 50%;
    background: white;
    padding: 10px;
}

.logo-section h1 {
    font-size: 2.5rem;
    margin-bottom: 10px;
    font-weight: 700;
}

.logo-section p {
    font-size: 1.1rem;
    opacity: 0.9;
}

.features {
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.feature-item {
    display: flex;
    align-items: center;
    gap: 15px;
    font-size: 1.1rem;
}

.feature-item i {
    font-size: 1.5rem;
    width: 30px;
}

.login-right {
    flex: 1;
    padding: 60px 40px;
    display: flex;
    align-items: center;
}

.login-form-container {
    width: 100%;
    max-width: 400px;
}

.login-header {
    text-align: center;
    margin-bottom: 40px;
}

.login-header h2 {
    font-size: 2rem;
    color: #333;
    margin-bottom: 10px;
}

.login-header p {
    color: #666;
    font-size: 1.1rem;
}

.form-group {
    margin-bottom: 25px;
}

.form-group label {
    display: block;
    margin-bottom: 8px;
    color: #333;
    font-weight: 600;
}

.form-group input {
    width: 100%;
    padding: 15px;
    border: 2px solid #e1e5e9;
    border-radius: 10px;
    font-size: 1rem;
    transition: border-color 0.3s ease;
}

.form-group input:focus {
    outline: none;
    border-color: #5b8c81;
}

.password-input {
    position: relative;
}

.password-toggle {
    position: absolute;
    right: 15px;
    top: 50%;
    transform: translateY(-50%);
    background: none;
    border: none;
    color: #666;
    cursor: pointer;
    font-size: 1.1rem;
}

.form-options {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
}

.checkbox-container {
    display: flex;
    align-items: center;
    gap: 8px;
    cursor: pointer;
    color: #666;
}

.checkbox-container input[type="checkbox"] {
    width: auto;
    margin: 0;
}

.forgot-password {
    color: #5b8c81;
    text-decoration: none;
    font-weight: 600;
}

.forgot-password:hover {
    text-decoration: underline;
}

.login-btn {
    width: 100%;
    padding: 15px;
    background: linear-gradient(135deg, #5b8c81 0%, #4a7c59 100%);
    color: white;
    border: none;
    border-radius: 10px;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    transition: transform 0.2s ease;
}

.login-btn:hover:not(:disabled) {
    transform: translateY(-2px);
}

.login-btn:disabled {
    opacity: 0.7;
    cursor: not-allowed;
}

.login-footer {
    text-align: center;
    margin-top: 30px;
    color: #666;
}

.login-footer a {
    color: #5b8c81;
    text-decoration: none;
    font-weight: 600;
}

.login-footer a:hover {
    text-decoration: underline;
}

/* Modal Styles */
.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
}

.modal-content {
    background: white;
    border-radius: 15px;
    padding: 30px;
    max-width: 500px;
    width: 90%;
    max-height: 90vh;
    overflow-y: auto;
}

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
}

.modal-header h3 {
    font-size: 1.5rem;
    color: #333;
    margin: 0;
}

.close-btn {
    background: none;
    border: none;
    font-size: 1.5rem;
    color: #666;
    cursor: pointer;
}

.register-form {
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.register-btn {
    padding: 15px;
    background: linear-gradient(135deg, #5b8c81 0%, #4a7c59 100%);
    color: white;
    border: none;
    border-radius: 10px;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    transition: transform 0.2s ease;
}

.register-btn:hover:not(:disabled) {
    transform: translateY(-2px);
}

/* Responsive Design */
@media (max-width: 768px) {
    .login-container {
        flex-direction: column;
        max-width: 100%;
    }
    
    .login-left {
        padding: 40px 20px;
    }
    
    .login-right {
        padding: 40px 20px;
    }
    
    .logo-section h1 {
        font-size: 2rem;
    }
    
    .features {
        gap: 15px;
    }
    
    .feature-item {
        font-size: 1rem;
    }
}
</style> 