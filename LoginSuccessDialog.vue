<template>
    <div v-if="showDialog" class="dialog-overlay" @click="closeDialog">
        <div class="dialog-content" @click.stop>
            <div class="dialog-header">
                <div class="logo-section">
                    <img src="logo-ss-plus-hor.png" alt="SÉCURITÉ SERVICES PLUS" class="dialog-logo">
                </div>
                <h2 class="dialog-title">🎉 Bienvenue dans WAVE PLUS v0.4</h2>
                <button class="close-button" @click="closeDialog">✕</button>
            </div>
            
            <div class="dialog-body">
                <div class="success-message">
                    <div class="success-icon">✅</div>
                    <p class="success-text">Connexion réussie !</p>
                    <p class="user-info">Connecté en tant que <strong>{{ userEmail }}</strong></p>
                </div>
                
                <div class="announcements-section">
                    <h3 class="announcements-title">📢 Annonces Importantes</h3>
                    
                    <!-- Equipment Tracker Maintenance -->
                    <div class="announcement-card maintenance">
                        <div class="announcement-icon">🔧</div>
                        <div class="announcement-content">
                            <h4>Equipment Tracker - Maintenance</h4>
                            <p>Le service Equipment Tracker est actuellement <strong>hors ligne</strong> et en cours de maintenance.</p>
                            <p class="status">🚧 Status: En maintenance</p>
                            <p class="note">Les fonctionnalités de suivi d'équipement seront disponibles prochainement.</p>
                        </div>
                    </div>
                    
                    <!-- WAVE PLUS v1.0 Coming Soon -->
                    <div class="announcement-card upcoming">
                        <div class="announcement-icon">🚀</div>
                        <div class="announcement-content">
                            <h4>WAVE PLUS Version 1.0 - Coming Soon!</h4>
                            <p>Une <strong>major update</strong> arrive en <strong>2026</strong> avec de nombreuses améliorations et nouvelles fonctionnalités.</p>
                            <div class="features-preview">
                                <span class="feature-tag">Interface améliorée</span>
                                <span class="feature-tag">Nouvelles fonctionnalités</span>
                                <span class="feature-tag">Performance optimisée</span>
                                <span class="feature-tag">Equipment Tracker</span>
                            </div>
                            <p class="release-info">📅 <strong>Sortie prévue:</strong> Début 2026</p>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="dialog-footer">
                <button class="btn btn-secondary" @click="closeDialog">Fermer</button>
                <button class="btn btn-primary" @click="proceedToPortal">
                    Continuer vers le Portail
                    <span class="arrow">→</span>
                </button>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    name: 'LoginSuccessDialog',
    props: {
        show: {
            type: Boolean,
            default: false
        },
        userEmail: {
            type: String,
            default: 'kbe@wave.tn'
        }
    },
    computed: {
        showDialog() {
            return this.show;
        }
    },
    methods: {
        closeDialog() {
            this.$emit('close');
        },
        proceedToPortal() {
            this.$emit('proceed');
        }
    }
}
</script>

<style scoped>
.dialog-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.7);
    backdrop-filter: blur(5px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 10000;
    animation: fadeIn 0.3s ease;
}

.dialog-content {
    background: rgba(255, 255, 255, 0.98);
    backdrop-filter: blur(10px);
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
    width: 90%;
    max-width: 600px;
    max-height: 80vh;
    overflow-y: auto;
    animation: slideIn 0.3s ease;
}

.dialog-header {
    position: relative;
    padding: 30px 30px 20px;
    text-align: center;
    border-bottom: 1px solid #e9ecef;
}

.logo-section {
    margin-bottom: 15px;
}

.dialog-logo {
    height: 40px;
    width: auto;
}

.dialog-title {
    font-size: 1.5em;
    font-weight: bold;
    background: linear-gradient(135deg, #667eea, #764ba2);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin: 10px 0;
}

.close-button {
    position: absolute;
    top: 20px;
    right: 20px;
    background: none;
    border: none;
    font-size: 1.5em;
    color: #999;
    cursor: pointer;
    padding: 5px;
    border-radius: 50%;
    transition: all 0.3s ease;
}

.close-button:hover {
    background: #f8f9fa;
    color: #666;
}

.dialog-body {
    padding: 30px;
}

.success-message {
    text-align: center;
    margin-bottom: 30px;
    padding: 20px;
    background: linear-gradient(135deg, #d4edda, #c3e6cb);
    border-radius: 15px;
    border: 1px solid #c3e6cb;
}

.success-icon {
    font-size: 2em;
    margin-bottom: 10px;
}

.success-text {
    font-size: 1.2em;
    font-weight: bold;
    color: #155724;
    margin-bottom: 5px;
}

.user-info {
    color: #155724;
    font-size: 0.9em;
}

.announcements-section {
    margin-top: 20px;
}

.announcements-title {
    font-size: 1.2em;
    color: #333;
    margin-bottom: 20px;
    text-align: center;
    font-weight: bold;
}

.announcement-card {
    background: white;
    border-radius: 15px;
    padding: 20px;
    margin-bottom: 15px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    border-left: 5px solid #667eea;
    transition: all 0.3s ease;
}

.announcement-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
}

.announcement-card.maintenance {
    border-left-color: #ffc107;
}

.announcement-card.upcoming {
    border-left-color: #28a745;
}

.announcement-icon {
    font-size: 1.5em;
    margin-bottom: 10px;
}

.announcement-content h4 {
    color: #333;
    margin-bottom: 10px;
    font-size: 1.1em;
}

.announcement-content p {
    color: #666;
    margin-bottom: 8px;
    line-height: 1.5;
}

.status {
    font-weight: bold;
    color: #856404;
}

.note {
    font-style: italic;
    font-size: 0.9em;
}

.features-preview {
    margin: 15px 0;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
}

.feature-tag {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: white;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 0.8em;
    font-weight: bold;
}

.release-info {
    font-weight: bold;
    color: #28a745;
    font-size: 1em;
}

.dialog-footer {
    padding: 20px 30px 30px;
    display: flex;
    gap: 15px;
    justify-content: flex-end;
    border-top: 1px solid #e9ecef;
}

.btn {
    padding: 12px 24px;
    border: none;
    border-radius: 10px;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
    font-size: 1em;
}

.btn-secondary {
    background: #f8f9fa;
    color: #333;
    border: 2px solid #dee2e6;
}

.btn-secondary:hover {
    background: #e9ecef;
}

.btn-primary {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: white;
    position: relative;
}

.btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
}

.arrow {
    margin-left: 8px;
    transition: transform 0.3s ease;
}

.btn-primary:hover .arrow {
    transform: translateX(3px);
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes slideIn {
    from {
        opacity: 0;
        transform: translateY(-30px) scale(0.95);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

/* Responsive Design */
@media (max-width: 768px) {
    .dialog-content {
        margin: 20px;
        width: calc(100% - 40px);
    }
    
    .dialog-body {
        padding: 20px;
    }
    
    .dialog-header {
        padding: 20px 20px 15px;
    }
    
    .dialog-footer {
        padding: 15px 20px 20px;
        flex-direction: column;
    }
    
    .features-preview {
        justify-content: center;
    }
}
</style>