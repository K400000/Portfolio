<script setup>
const scrollTo = (id) => {
    document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
};
</script>

<template>
    <header class="fixed-top sticky-top w-100 flex-column navbar-glass" style="z-index: 1030;">
        <div class="collapse" id="navbarToggleExternalContent" data-bs-theme="dark">
            <div class="p-4 text-center" style="background-color: #0A0C14; border-bottom: 1px solid rgba(255, 255, 255, 0.12);">
                <ul class="navbar-nav w-100">
                    <li class="nav-item mb-3">
                        <a href="#" class="nav-link text-white fs-5 fw-bold" @click.prevent="scrollTo('profile')" data-bs-toggle="collapse" data-bs-target="#navbarToggleExternalContent">Profile</a>
                    </li>
                    <li class="nav-item">
                        <a href="#" class="nav-link text-white fs-5 fw-bold" @click.prevent="scrollTo('academic-records')" data-bs-toggle="collapse" data-bs-target="#navbarToggleExternalContent">Academic Records</a>
                    </li>
                </ul>
            </div>
        </div>
        <nav class="navbar navbar-expand-md" data-bs-theme="dark">
            <div class="container-fluid">
                <!-- Brand -->
                <a href="#" class="navbar-brand text-white fw-bold">
                    <i class="bi bi-mortarboard-fill" style="color: #00D48C; font-size: 1.5rem;"></i>
                    PORTFOLIO
                </a>
                <!-- Burger Button -->
                <button class="navbar-toggler border-0 shadow-none" type="button" data-bs-toggle="collapse" data-bs-target="#navbarToggleExternalContent" aria-controls="navbarToggleExternalContent" aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                
                <!-- Desktop Nav -->
                <div class="collapse navbar-collapse d-none d-md-block" id="navbarNav">
                    <ul class="navbar-nav absolute-center mx-auto mb-2 mb-lg-0">
                        <li class="nav-item">
                            <a href="#" class="nav-link text-white active" @click.prevent="scrollTo('profile')">Profile</a>
                        </li>
                        <li class="nav-item">
                            <a href="#" class="nav-link text-white" @click.prevent="scrollTo('academic-records')">Academic Records</a>
                        </li>
                    </ul>
                </div>
            </div>
        </nav>
        
    </header>
</template>

<style lang="scss" scoped>
.navbar-glass {
    background-color: #0A0C14;
    backdrop-filter: blur(16px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    box-shadow: 0 4px 30px rgba(255, 255, 255, 0.03);
}

.absolute-center {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 2rem;
}
</style>
