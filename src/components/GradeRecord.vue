<template>
    <section id="academic-records" class="grade-section pt-5 pb-3" style="min-height: calc(100vh - 100px); background-color: #0B0B0B;">
        <div class="container-fluid px-4 px-lg-5">
            <div class="row align-items-end mb-4 g-3">
                <div class="col-12 col-lg-5">
                    <p class="label-teal mb-1">
                        <span class="line-accent me-2"></span>TRANSCRIPTS
                    </p>
                    <h1 class="text-white fw-black mb-1" style="font-size: 2.5rem;">Academic Records</h1>
                </div>
                <!-- Controls -->
                <div class="col-12 col-lg-7 d-flex align-items-center gap-3 justify-content-lg-end flex-wrap">
                    <!-- Semester Filter -->
                    <select v-model="selectedFilter" class="form-select filter-select" style="width: auto; min-width: 160px;">
                        <option value="">All Semesters</option>
                        <option value="1-1">Year 1 Sem 1</option>
                        <option value="1-2">Year 1 Sem 2</option>
                        <option value="2-1">Year 2 Sem 1</option>
                        <option value="2-2">Year 2 Sem 2</option>
                        <option value="3-1">Year 3 Sem 1</option>
                        <option value="3-2">Year 3 Sem 2</option>
                    </select>
                    <!-- Search -->
                    <div class="search-wrap d-flex align-items-center gap-2 px-3">
                        <i class="bi bi-search text-secondary"></i>
                        <input
                            v-model="searchQuery"
                            type="text"
                            class="search-input"
                            placeholder="Search Courses..."
                        />
                    </div>
                    <!-- Edit Records Button -->
                    <button class="btn btn-edit-record fw-bold d-inline-flex align-items-center gap-2 px-4 py-2" @click="openModal">
                        EDIT RECORDS
                    </button>
                </div>
            </div>

            <!-- Table -->
            <div class="table-card rounded-4">
                <div class="table-header row g-0 px-4 py-3">
                    <div class="col-3"><span class="col-label">YEAR &amp; SEMESTER</span></div>
                    <div class="col-2"><span class="col-label">CODE</span></div>
                    <div class="col-4"><span class="col-label">COURSE NAME</span></div>
                    <div class="col-2 text-center"><span class="col-label">CREDITS</span></div>
                    <div class="col-1 text-center"><span class="col-label">GRADE</span></div>
                </div>
                <!-- Scrolly -->
                <div class="table-body">
                    <div v-if="filteredCourses.length === 0" class="text-center py-5 text-secondary">No courses found.</div>
                    <div
                        v-for="(course, index) in filteredCourses"
                        :key="index"
                        class="table-row row g-0 px-4 py-3 align-items-center"
                        :class="{ 'row-even': index % 2 !== 0 }"
                    >
                        <div class="col-3">
                            <p class="text-white fw-semibold mb-0" style="font-size: 0.9rem;">Year {{ course.year }}</p>
                            <p class="text-secondary mb-0" style="font-size: 0.75rem;">SEM {{ course.semester }}</p>
                        </div>
                        <div class="col-2"><span class="course-code">{{ course.code }}</span></div>
                        <div class="col-4"><span class="text-white" style="font-size: 0.9rem;">{{ course.name }}</span></div>
                        <div class="col-2 text-center"><span class="text-white" style="font-size: 0.9rem;">{{ course.credits }}</span></div>
                        <div class="col-1 text-center">
                            <span :class="['grade-badge', 'grade-' + course.grade.replace('+', 'plus')]">{{ course.grade }}</span>
                        </div>
                    </div>
                </div>
            </div>
            <div class="d-flex align-items-center gap-5 mt-4">
                <span class="text-white fw-bold" style="font-size: 1rem;">GPA : <span class="gpa-value">{{ gpa }}</span></span>
                <span class="text-white fw-bold" style="font-size: 1rem;">TOTAL CREDITS : <span class="text-white fw-black">{{ totalCredits }}</span></span>
            </div>
        </div>
    </section>

    <!-- Modal -->
    <Teleport to="body">
        <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
            <div class="modal-box rounded-4">
                <div class="modal-header-bar d-flex align-items-center justify-content-between px-4 py-3">
                    <div class="d-flex align-items-center gap-2">
                        <button v-if="editMode === 'form'" class="btn-back" @click="editMode = 'list'" title="Back to list">
                            <i class="bi bi-arrow-left"></i>
                        </button>
                        <h5 class="text-white fw-bold mb-0">
                            <i class="bi bi-journal-text me-2 icon-teal"></i>
                            {{ editMode === 'list' ? 'Edit Records' : (editIndex === -1 ? 'New Course' : 'Edit Course') }}
                        </h5>
                    </div>
                    <button class="btn-close-modal" @click="showModal = false"><i class="bi bi-x-lg"></i></button>
                </div>
                <!-- List View -->
                <div v-if="editMode === 'list'" class="modal-scroll px-2 py-2">
                    <div class="px-2 pb-2">
                        <button class="btn-add-course w-100 d-flex align-items-center justify-content-center gap-2" @click="createCourse">
                            <i class="bi bi-plus-circle-fill"></i> Add New Course
                        </button>
                    </div>
                    <!-- Course list -->
                    <div
                        v-for="(course, index) in grades.courses"
                        :key="course.id ?? index"
                        class="course-list-row d-flex align-items-center justify-content-between px-3 py-2 rounded-3 mx-2 mb-1"
                    >
                        <!-- Click area → edit -->
                        <div class="d-flex align-items-center gap-3 flex-grow-1 course-select-area" @click="selectCourse(course)">
                            <span :class="['grade-badge-sm', 'grade-' + course.grade.replace('+','plus')]">{{ course.grade }}</span>
                            <div>
                                <p class="text-white fw-semibold mb-0" style="font-size: 0.88rem;">{{ course.name }}</p>
                                <p class="text-secondary mb-0" style="font-size: 0.75rem;">{{ course.code }} &nbsp;·&nbsp; Year {{ course.year }} Sem {{ course.semester }} &nbsp;·&nbsp; {{ course.credits }} cr.</p>
                            </div>
                        </div>
                        <!-- Delete -->
                        <button class="btn-delete" @click.stop="deleteCourse(course.id)" title="Delete">
                            <i class="bi bi-trash3"></i>
                        </button>
                    </div>
                    <p v-if="grades.courses.length === 0" class="text-center text-secondary py-4 mb-0">No courses yet.</p>
                </div>

                <!-- Form -->
                <div v-if="editMode === 'form'" class="modal-scroll px-4 py-3">
                    <div class="row g-3">
                        <div class="col-6">
                            <label class="form-label-dark">Year</label>
                            <input v-model.number="editForm.year" type="number" min="1" max="6" class="form-ctrl" />
                        </div>
                        <div class="col-6">
                            <label class="form-label-dark">Semester</label>
                            <input v-model.number="editForm.semester" type="number" min="1" max="3" class="form-ctrl" />
                        </div>
                        <div class="col-5">
                            <label class="form-label-dark">Course Code</label>
                            <input v-model="editForm.code" type="text" class="form-ctrl" placeholder="e.g. CS-301" />
                        </div>
                        <div class="col-7">
                            <label class="form-label-dark">Course Name</label>
                            <input v-model="editForm.name" type="text" class="form-ctrl" placeholder="e.g. Data Structures" />
                        </div>
                        <div class="col-6">
                            <label class="form-label-dark">Credits</label>
                            <input v-model.number="editForm.credits" type="number" min="1" max="4" class="form-ctrl" />
                        </div>
                        <div class="col-6">
                            <label class="form-label-dark">Grade</label>
                            <select v-model="editForm.grade" class="form-ctrl">
                                <option v-for="g in gradeOptions" :key="g" :value="g">{{ g }}</option>
                            </select>
                        </div>
                    </div>
                </div>

                <!-- Modal Footer -->
                <div class="modal-footer-bar d-flex justify-content-end gap-2 px-4 py-3">
                    <template v-if="editMode === 'form'">
                        <button class="btn-cancel" @click="editMode = 'list'">Cancel</button>
                        <button class="btn-save" @click="saveCourse">
                            <i class="bi bi-check-lg me-1"></i>{{ editId === null ? 'Add Course' : 'Save Changes' }}
                        </button>
                    </template>
                    <template v-else>
                        <button class="btn-cancel" @click="showModal = false">Close</button>
                    </template>
                </div>

            </div>
        </div>
    </Teleport>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';

const grades = ref({ courses: [] });

onMounted(async () => {
    try {
        const res = await fetch('http://localhost:3000/courses');
        grades.value.courses = await res.json();
    } catch (error) {
        console.error('Error fetching courses:', error);
    }
});
const selectedFilter = ref('');
const searchQuery    = ref('');

// Modal State
const showModal = ref(false);
const editMode  = ref('list'); // 'list' | 'form'
const editId    = ref(null);   // null = new course
const editForm  = ref({ year: 1, semester: 1, code: '', name: '', credits: 3, grade: 'A' });
const gradeOptions = ['A', 'B+', 'B', 'C+', 'C', 'D+', 'D', 'F', 'W', 'P'];

function openModal() {
    editMode.value = 'list';
    showModal.value = true;
}

function selectCourse(course) {
    editId.value = course.id;
    editForm.value = JSON.parse(JSON.stringify(course));
    editMode.value = 'form';
}

function createCourse() {
    editId.value = null;
    editForm.value = { year: 1, semester: 1, code: '', name: '', credits: 3, grade: 'A' };
    editMode.value = 'form';
}

async function saveCourse() {
    const payload = { year: editForm.value.year, semester: editForm.value.semester, code: editForm.value.code, name: editForm.value.name, credits: editForm.value.credits, grade: editForm.value.grade };
     if (editForm.value.credits < 0 || editForm.value.credits > 4) {
        alert("กรุณากรอกหน่วยกิตให้อยู่ในช่วง 0 ถึง 4 เท่านั้น");
        return;
    }

    if (editId.value === null) {
        try {
            const res = await fetch('http://localhost:3000/courses', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            const newCourse = await res.json();
            grades.value.courses.push(newCourse);
        } catch (error) { console.error('Error adding course:', error); }
    } else {
        try {
            const res = await fetch(`http://localhost:3000/courses/${editId.value}`, {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ id: String(editId.value), ...payload })
            });
            const updated = await res.json();
            const idx = grades.value.courses.findIndex(c => c.id === editId.value);
            if (idx !== -1) grades.value.courses.splice(idx, 1, updated);
        } catch (error) { console.error('Error updating course:', error); }
    }
    editMode.value = 'list';
}

async function deleteCourse(id) {
    try {
        await fetch(`http://localhost:3000/courses/${id}`, { method: 'DELETE' });
        const idx = grades.value.courses.findIndex(c => c.id === id);
        if (idx !== -1) grades.value.courses.splice(idx, 1);
    } catch (error) { console.error('Error deleting course:', error); }
}
const gradePoints = { 'A': 4.0, 'B+': 3.5, 'B': 3.0, 'C+': 2.5, 'C': 2.0, 'D+': 1.5, 'D': 1.0, 'F': 0.0, 'W': 0.0, 'P': 0.0 };

const filteredCourses = computed(() =>
    grades.value.courses.filter(course => {
        const matchFilter = !selectedFilter.value ||
            selectedFilter.value === `${course.year}-${course.semester}`;
        const q = searchQuery.value.toLowerCase();
        const matchSearch = !q ||
            course.name.toLowerCase().includes(q) ||
            course.code.toLowerCase().includes(q);
        return matchFilter && matchSearch;
    })
);

const totalCredits = computed(() => {
    return grades.value.courses.filter(c => c.grade !== 'W').reduce((s, c) => s + c.credits, 0);
});

const gpa = computed(() => {
    const countable = grades.value.courses.filter(c => c.grade !== 'W' && c.grade !== 'P');
    const pts = countable.reduce((s, c) => s + (gradePoints[c.grade] ?? 0) * c.credits, 0);
    const cr  = countable.reduce((s, c) => s + c.credits, 0);
    return cr === 0 ? '0.00' : (pts / cr).toFixed(2);
});
</script>

<style lang="scss" scoped>
/* Brand */
.label-teal { color: #00D48C; font-size: 0.75rem; letter-spacing: 0.18em; font-weight: 600; text-transform: uppercase; display: flex; align-items: center; }
.line-accent { display: inline-block; width: 28px; height: 2px; background-color: #00D48C; }
.icon-teal { color: #00D48C; }
.gpa-value { color: #00D48C; font-weight: 900; }

/* Controls */
.filter-select {
    background-color: #131519; border: 1px solid rgba(255,255,255,0.1); color: #fff; font-size: 0.85rem; border-radius: 8px;
    &:focus { box-shadow: none; border-color: #00D48C; }
    option { background-color: #131519; }
}
.search-wrap { background-color: #131519; border: 1px solid rgba(255,255,255,0.1); border-radius: 8px; height: 38px; &:focus-within { border-color: #00D48C; } }
.search-input { background: transparent; border: none; outline: none; color: #fff; font-size: 0.85rem; width: 180px; &::placeholder { color: rgba(255,255,255,0.3); } }
.btn-edit-record { background-color: #00D48C; color: #000; font-size: 0.78rem; letter-spacing: 0.1em; border-radius: 8px; border: none; transition: background-color 0.2s; &:hover { background-color: #00b879; } }

/* Table Card */
.table-card { background-color: #101318; border: 1px solid rgba(255,255,255,0.06); overflow: hidden; }
.table-header { border-bottom: 1px solid rgba(255,255,255,0.07); position: sticky; top: 0; background-color: #101318; z-index: 1; }
.col-label { font-size: 0.7rem; color: rgba(255,255,255,0.4); letter-spacing: 0.12em; text-transform: uppercase; font-weight: 600; }
.table-body {
    max-height: 480px; overflow-y: auto;
    &::-webkit-scrollbar { width: 4px; }
    &::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.12); border-radius: 4px; &:hover { background: #00D48C; } }
}
.table-row { border-bottom: 1px solid rgba(255,255,255,0.04); transition: background-color 0.15s; &:hover { background-color: rgba(0,212,140,0.04); } &.row-even { background-color: rgba(255,255,255,0.01); } }
.course-code { font-size: 0.85rem; font-weight: 700; color: #00D48C; letter-spacing: 0.03em; }

/* Grade Badge */
.grade-badge { display: inline-flex; align-items: center; justify-content: center; width: 36px; height: 36px; border-radius: 8px; font-size: 0.75rem; font-weight: 700; }
.grade-badge-sm { display: inline-flex; align-items: center; justify-content: center; width: 30px; height: 30px; border-radius: 6px; font-size: 0.7rem; font-weight: 700; flex-shrink: 0; }
.grade-A     { background-color: #1a4d3a; color: #00D48C; }
.grade-Bplus { background-color: #1e3a5f; color: #5b9bd5; }
.grade-B     { background-color: #1a2d4d; color: #4a8ec2; }
.grade-Cplus { background-color: #2d2d50; color: #8080d0; }
.grade-C     { background-color: #252550; color: #7070c8; }
.grade-Dplus { background-color: #4d2d10; color: #d98c40; }
.grade-D     { background-color: #4d2010; color: #d06020; }
.grade-F     { background-color: #4d1010; color: #d04040; }
.grade-W     { background-color: #2a2a2a; color: #888888; }

/* ─── Modal ─── */
.modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.75); backdrop-filter: blur(4px); z-index: 9999; display: flex; align-items: center; justify-content: center; }
.modal-box { background: #0F1220; border: 1px solid rgba(255,255,255,0.1); width: min(540px, 92vw); max-height: 88vh; display: flex; flex-direction: column; overflow: hidden; box-shadow: 0 24px 80px rgba(0,0,0,0.6); }
.modal-header-bar { border-bottom: 1px solid rgba(255,255,255,0.08); flex-shrink: 0; }
.modal-footer-bar { border-top: 1px solid rgba(255,255,255,0.08); flex-shrink: 0; background: #0F1220; }
.modal-scroll {
    overflow-y: auto; flex: 1;
    &::-webkit-scrollbar { width: 4px; }
    &::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.12); border-radius: 4px; &:hover { background: #00D48C; } }
}

/* Course list row */
.course-list-row {
    cursor: default;
    transition: background-color 0.15s;
    &:hover { background-color: rgba(255,255,255,0.04); }
}
.course-select-area { cursor: pointer; }

/* Buttons */
.btn-close-modal { background: transparent; border: none; color: rgba(255,255,255,0.5); font-size: 1rem; cursor: pointer; padding: 0.25rem; transition: color 0.2s; &:hover { color: #fff; } }
.btn-back { background: transparent; border: 1px solid rgba(255,255,255,0.15); color: rgba(255,255,255,0.6); border-radius: 6px; padding: 0.2rem 0.55rem; cursor: pointer; transition: all 0.2s; &:hover { color: #fff; border-color: rgba(255,255,255,0.4); } }
.btn-delete { background: transparent; border: none; color: rgba(255,80,80,0.55); font-size: 0.95rem; cursor: pointer; padding: 0.25rem 0.4rem; border-radius: 6px; transition: all 0.15s; flex-shrink: 0; &:hover { color: #ff5555; background: rgba(255,80,80,0.1); } }
.btn-add-course { background: rgba(0,212,140,0.08); border: 1px dashed rgba(0,212,140,0.35); color: #00D48C; border-radius: 8px; padding: 0.55rem; font-size: 0.82rem; font-weight: 600; cursor: pointer; letter-spacing: 0.05em; transition: all 0.2s; &:hover { background: rgba(0,212,140,0.15); border-color: #00D48C; } }
.btn-cancel { background: transparent; border: 1px solid rgba(255,255,255,0.15); color: rgba(255,255,255,0.6); border-radius: 6px; padding: 0.45rem 1.2rem; font-size: 0.85rem; cursor: pointer; transition: all 0.2s; &:hover { border-color: rgba(255,255,255,0.4); color: #fff; } }
.btn-save { background: #00D48C; border: none; color: #000; border-radius: 6px; padding: 0.45rem 1.4rem; font-size: 0.85rem; font-weight: 700; cursor: pointer; transition: background-color 0.2s; &:hover { background: #00b879; } }

/* Form */
.form-label-dark { display: block; font-size: 0.72rem; color: rgba(255,255,255,0.5); margin-bottom: 0.3rem; letter-spacing: 0.05em; }
.form-ctrl { width: 100%; background: #161b2e; border: 1px solid rgba(255,255,255,0.1); border-radius: 6px; color: #fff; font-size: 0.9rem; padding: 0.45rem 0.75rem; outline: none; transition: border-color 0.2s; &:focus { border-color: #00D48C; } &::placeholder { color: rgba(255,255,255,0.25); } option { background: #161b2e; } }
</style>