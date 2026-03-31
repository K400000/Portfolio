<script setup>
import { ref, onMounted } from 'vue';

const profile = ref({
    id: null, 
    firstName: '', 
    lastName: '', 
    studentId: '', 
    major: '',
    university: '', 
    school: '', 
    age: 0, 
    year: 1, 
    semester: 1,
    photo: '', 
    activities: [], 
    socialLinks: []
});
const showModal = ref(false);
const form = ref({});

onMounted(async () => {
    try {
        const res = await fetch('http://localhost:3000/profile');
        const data = await res.json();
        profile.value = data;
    } catch (error) {
        console.error('Error fetching profile:', error);
    }
});

function openModal() {
    form.value = JSON.parse(JSON.stringify(profile.value));
    showModal.value = true;
}

async function saveChanges() {
    try {
        const payload = JSON.parse(JSON.stringify(form.value));
        const res = await fetch('http://localhost:3000/profile', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
        });
        const updated = await res.json();
        profile.value = updated;
        showModal.value = false;
    } catch (error) {
        console.error('Error updating profile:', error);
    }
}

function cancelModal() {
    showModal.value = false;
}
</script>

<template>
    <section id="profile" class="profile-section pt-5 pb-5" style="min-height: calc(100vh - 60px); background-color: #0A0C14;">
        <div class="container-fluid px-5">
            <div class="row g-4 align-items-start">
                <!-- Left  -->
                <div class="profile-right col-12 col-lg-5 d-flex justify-content-lg-end">
                    <div class="profile-card rounded-4 overflow-hidden d-flex flex-column">
                        <!-- Photo area -->
                        <div class="card-photo flex-grow-1">
                            <img
                                src="../assets/profile.jpg"
                                :alt="profile.firstName"
                                class="w-100 h-100 object-fit-cover"
                                onerror="this.style.display='none'"
                            />
                        </div>
                        <!-- Card Footer -->
                        <div class="p-3">
                            <p class="text-white fw-bold fs-4 mb-1">{{ profile.firstName }}, {{ profile.age }}</p>
                            <p class="label-teal mb-0 text-uppercase fw-semibold d-flex align-items-center gap-1"
                               style="font-size: 0.7rem; letter-spacing: 0.1em;">
                                <i class="bi bi-check-circle-fill"></i>
                                YEAR {{ profile.year }} , SEMESTER {{ profile.semester }}
                            </p>
                        </div>
                    </div>
                </div>
                <!-- Right -->
                <div class="profile-left col-12 col-lg-7 pe-lg-5">
                    <p class="label-teal mb-1">SCHOLAR</p>
                    <h1 class="student-name text-white text-uppercase lh-1 mb-0">
                        {{ profile.firstName }}<br />{{ profile.lastName }}
                    </h1>
                    <hr class="border-secondary my-4" style="width: 45%; opacity: 0.35;" />
                    <div class="row g-3 mb-4">
                        <!-- Student ID -->
                        <div class="col-5 d-flex align-items-start gap-2">
                            <i class="bi bi-person-vcard-fill icon-teal fs-5 mt-1"></i>
                            <div>
                                <p class="label-teal mb-0" style="font-size: 0.62rem; letter-spacing: 0.15em;">STUDENT ID</p>
                                <p class="text-white fw-semibold mb-0">{{ profile.studentId }}</p>
                            </div>
                        </div>
                        <!-- Major -->
                        <div class="col-7 d-flex align-items-start gap-2">
                            <i class="bi bi-book-fill icon-teal fs-5 mt-1"></i>
                            <div>
                                <p class="label-teal mb-0" style="font-size: 0.62rem; letter-spacing: 0.15em;">MAJOR</p>
                                <p class="text-white fw-semibold mb-0">{{ profile.major }}</p>
                            </div>
                        </div>
                        <!-- University -->
                        <div class="col-5 d-flex align-items-start gap-2">
                            <i class="bi bi-building-fill icon-teal fs-5 mt-1"></i>
                            <div>
                                <p class="label-teal mb-0" style="font-size: 0.62rem; letter-spacing: 0.15em;">UNIVERSITY</p>
                                <p class="text-white fw-semibold mb-0">{{ profile.university }}</p>
                            </div>
                        </div>
                        <!-- School -->
                        <div class="col-7 d-flex align-items-start gap-2">
                            <i class="bi bi-bank2 icon-teal fs-5 mt-1"></i>
                            <div>
                                <p class="label-teal mb-0" style="font-size: 0.62rem; letter-spacing: 0.15em;">SCHOOL</p>
                                <p class="text-white fw-semibold mb-0">{{ profile.school }}</p>
                            </div>
                        </div>
                    </div>
                    <hr class="border-secondary my-4" style="width: 45%; opacity: 0.35;" />
                    <!-- Activities -->
                    <ul class="list-unstyled d-flex flex-column gap-3 mb-4">
                        <li
                            v-for="(item, index) in profile.activities"
                            :key="index"
                            class="d-flex align-items-center gap-3 text-white"
                        >
                            <i :class="item.icon" class="icon-teal fs-5 flex-shrink-0"></i>
                            <span style="font-size: 0.95rem;">{{ item.text }}</span>
                        </li>
                    </ul>
                    <!-- Edit Button -->
                    <button
                        class="btn btn-edit d-inline-flex align-items-center gap-2 px-4 py-2 fw-bold text-white"
                        @click="openModal"
                    >
                        <i class="bi bi-pencil-square text-white"></i>
                        EDIT PROFILE
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!--Modal-->
    <Teleport to="body">
        <div v-if="showModal" class="modal-overlay" @click.self="cancelModal">
            <div class="modal-box rounded-4">
                <!-- Modal Header -->
                <div class="modal-header-bar d-flex align-items-center justify-content-between px-4 py-3">
                    <h5 class="text-white fw-bold mb-0">
                        <i class="bi bi-pencil-square me-2 icon-teal"></i>Edit Profile
                    </h5>
                    <button class="btn-close-modal" @click="cancelModal">
                        <i class="bi bi-x-lg"></i>
                    </button>
                </div>

                <!-- Modal Body (scrollable) -->
                <div class="modal-scroll px-4 py-3">

                    <!-- Section: Personal Info -->
                    <p class="section-label">Personal Info</p>
                    <div class="row g-3 mb-3">
                        <div class="col-6">
                            <label class="form-label-dark">First Name</label>
                            <input v-model="form.firstName" type="text" class="form-ctrl" />
                        </div>
                        <div class="col-6">
                            <label class="form-label-dark">Last Name</label>
                            <input v-model="form.lastName" type="text" class="form-ctrl" />
                        </div>
                        <div class="col-6">
                            <label class="form-label-dark">Age</label>
                            <input v-model.number="form.age" type="number" min="1" class="form-ctrl" />
                        </div>
                        <div class="col-6">
                            <label class="form-label-dark">Student ID</label>
                            <input v-model="form.studentId" type="text" class="form-ctrl" />
                        </div>
                    </div>

                    <!-- Section: Academic -->
                    <p class="section-label mt-2">Academic</p>
                    <div class="row g-3 mb-3">
                        <div class="col-12">
                            <label class="form-label-dark">Major</label>
                            <input v-model="form.major" type="text" class="form-ctrl" />
                        </div>
                        <div class="col-12">
                            <label class="form-label-dark">University</label>
                            <input v-model="form.university" type="text" class="form-ctrl" />
                        </div>
                        <div class="col-12">
                            <label class="form-label-dark">School</label>
                            <input v-model="form.school" type="text" class="form-ctrl" />
                        </div>
                        <div class="col-6">
                            <label class="form-label-dark">Year</label>
                            <input v-model.number="form.year" type="number" min="1" max="6" class="form-ctrl" />
                        </div>
                        <div class="col-6">
                            <label class="form-label-dark">Semester</label>
                            <input v-model.number="form.semester" type="number" min="1" max="3" class="form-ctrl" />
                        </div>
                    </div>

                    <!-- Activities -->
                    <p class="section-label mt-2">More</p>
                    <div class="d-flex flex-column gap-2 mb-3">
                        <div
                            v-for="(item, index) in form.activities"
                            :key="index"
                            class="d-flex align-items-center gap-2"
                        >
                            <i :class="item.icon" class="icon-teal fs-5 flex-shrink-0"></i>
                            <input v-model="form.activities[index].text" type="text" class="form-ctrl flex-grow-1" :placeholder="`Activity ${index + 1}`" />
                        </div>
                    </div>

                    <!-- Social Links -->
                    <p class="section-label mt-2">Social Links</p>
                    <div class="d-flex flex-column gap-2 mb-2">
                        <div
                            v-for="(social, index) in form.socialLinks"
                            :key="index"
                            class="d-flex align-items-center gap-3"
                        >
                            <i :class="social.icon" class="fs-5 flex-shrink-0" :style="{ color: social.color }"></i>
                            <span class="social-platform-name">{{ social.platform }}</span>
                            <input v-model="form.socialLinks[index].url" type="url" class="form-ctrl flex-grow-1" :placeholder="`https://...`" />
                        </div>
                    </div>

                </div>
                <!-- Modal Footer -->
                <div class="modal-footer-bar d-flex justify-content-end gap-2 px-4 py-3">
                    <button class="btn-cancel" @click="cancelModal">Cancel</button>
                    <button class="btn-save" @click="saveChanges">
                        <i class="bi bi-check-lg me-1"></i>Save Changes
                    </button>
                </div>
            </div>
        </div>
    </Teleport>
</template>


<style lang="scss" scoped>
/* Brand Colors */
.label-teal {
    color: #00D48C;
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    font-weight: 600;
    text-transform: uppercase;
}

.icon-teal { color: #00D48C; }

/* Hero Name */
.student-name {
    font-size: clamp(3rem, 7vw, 5.5rem);
    font-weight: 900;
}

/* Profile Card */
.profile-card {
    background-color: #0F1220;
    width: 380px;
    min-height: 500px;
    border: 2px solid rgba(255, 255, 255, 0.18);
    box-shadow: 0 0 0 4px rgba(30, 40, 70, 0.7);
}

.profile-right { padding-right: 2rem; }

.card-photo {
    min-height: 360px;
    background-color: #0F1220;

    img { display: block; width: 100%; height: 100%; object-fit: cover; }
}

/* Edit Button */
.btn-edit {
    background-color: #00D48C;
    color: #ffffff;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    border-radius: 8px;
    border: none;
    transition: background-color 0.2s ease;

    &:hover { background-color: #00b879; color: #ffffff; }
}

/* ====== Modal ====== */
.modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.75);
    backdrop-filter: blur(4px);
    z-index: 9999;
    display: flex;
    align-items: center;
    justify-content: center;
}

.modal-box {
    background: #0F1220;
    border: 1px solid rgba(255, 255, 255, 0.1);
    width: min(560px, 92vw);
    max-height: 88vh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    box-shadow: 0 24px 80px rgba(0, 0, 0, 0.6);
}

.modal-header-bar {
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    flex-shrink: 0;
}

.modal-footer-bar {
    border-top: 1px solid rgba(255, 255, 255, 0.08);
    flex-shrink: 0;
    background: #0F1220;
}

.modal-scroll {
    overflow-y: auto;
    flex: 1;

    &::-webkit-scrollbar { width: 4px; }
    &::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.12); border-radius: 4px; }
    &::-webkit-scrollbar-thumb:hover { background: #00D48C; }
}

.btn-close-modal {
    background: transparent;
    border: none;
    color: rgba(255,255,255,0.5);
    font-size: 1rem;
    cursor: pointer;
    padding: 0.25rem;
    transition: color 0.2s;

    &:hover { color: #ffffff; }
}

.section-label {
    font-size: 0.68rem;
    color: #00D48C;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    font-weight: 700;
    margin-bottom: 0.5rem;
    border-bottom: 1px solid rgba(0, 212, 140, 0.2);
    padding-bottom: 0.3rem;
}

.form-label-dark {
    display: block;
    font-size: 0.72rem;
    color: rgba(255,255,255,0.5);
    margin-bottom: 0.3rem;
    letter-spacing: 0.05em;
}

.form-ctrl {
    width: 100%;
    background: #161b2e;
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 6px;
    color: #ffffff;
    font-size: 0.9rem;
    padding: 0.45rem 0.75rem;
    outline: none;
    transition: border-color 0.2s;

    &:focus { border-color: #00D48C; }
    &::placeholder { color: rgba(255,255,255,0.25); }
}

.social-platform-name {
    font-size: 0.8rem;
    color: rgba(255,255,255,0.6);
    min-width: 72px;
}

.btn-cancel {
    background: transparent;
    border: 1px solid rgba(255,255,255,0.15);
    color: rgba(255,255,255,0.6);
    border-radius: 6px;
    padding: 0.45rem 1.2rem;
    font-size: 0.85rem;
    cursor: pointer;
    transition: all 0.2s;

    &:hover { border-color: rgba(255,255,255,0.4); color: #fff; }
}

.btn-save {
    background: #00D48C;
    border: none;
    color: #000;
    border-radius: 6px;
    padding: 0.45rem 1.4rem;
    font-size: 0.85rem;
    font-weight: 700;
    cursor: pointer;
    transition: background-color 0.2s;

    &:hover { background: #00b879; }
}
</style>