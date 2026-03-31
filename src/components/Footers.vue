<template>
    <footer class="footer-bar py-4 py-md-5 px-4 px-lg-5">
        <div class="container-fluid">
            <div class="row align-items-center">

                <!-- Left: Copyright -->
                <div class="col-12 col-lg-4 text-center text-lg-start mb-3 mb-lg-0">
                    <span class="footer-text">
                        &copy; COPYRIGHT SUPASIN KHAMPHAYAE PORTFOLIO FOR PRACTICUM
                    </span>
                </div>

                <!-- Center: Social Icons -->
                <div class="col-12 col-lg-4 d-flex justify-content-center align-items-center gap-4">
                    <a v-for="(social, index) in socialLinks" 
                       :key="index"
                       :href="social.url" 
                       target="_blank" 
                       class="social-link" 
                       :title="social.platform" 
                       :style="{ color: social.color }">
                        <i :class="social.icon"></i>
                    </a>
                </div>

            </div>
        </div>
    </footer>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const socialLinks = ref([]);

onMounted(async () => {
    try {
        const res = await fetch('http://localhost:3000/profile');
        const data = await res.json();
        if (data && data.socialLinks) {
            socialLinks.value = data.socialLinks;
        }
    } catch (error) {
        console.error('Error fetching social links for footer:', error);
    }
});
</script>

<style lang="scss" scoped>
.footer-bar {
    background-color: #0A0C14;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
    min-height: 100px;
    display: flex;
    align-items: center;
}

.footer-text {
    font-size: 0.75rem;
    color: rgba(255, 255, 255, 0.45);
    letter-spacing: 0.08em;
    text-transform: uppercase;
}

.social-link {
    font-size: 1.4rem;
    text-decoration: none;
    transition: transform 0.2s ease, opacity 0.2s ease;

    &:hover {
        transform: translateY(-3px);
        opacity: 0.8;
    }
}
</style>