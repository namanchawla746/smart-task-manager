<script setup>
import { ref, computed, watch } from "vue";

const newTask = ref("");
const search = ref("");
const filter = ref("All");

const priority = ref("Medium");
const dueDate = ref("");

const darkMode = ref(false);

const snackbar = ref(false);
const snackbarText = ref("");

const editDialog = ref(false);

const editIndex = ref(-1);
const editTask = ref("");
const editPriority = ref("Medium");
const editDueDate = ref("");

const tasks = ref(
  JSON.parse(localStorage.getItem("tasks")) || []
);
function addTask() {
  if (!newTask.value.trim()) return;

  tasks.value.push({
    text: newTask.value,
    completed: false,
    priority: priority.value,
    dueDate: dueDate.value,
    date: new Date().toLocaleDateString(),
  });

  newTask.value = "";
  priority.value = "Medium";
  dueDate.value = "";

  snackbarText.value = "Task Added Successfully";
  snackbar.value = true;
}
function deleteTask(index) {
  const actualIndex =
    tasks.value.indexOf(filteredTasks.value[index]);

  tasks.value.splice(actualIndex, 1);

  snackbarText.value = "Task Deleted";
  snackbar.value = true;
}

function toggleTask(index) {
  const actualIndex =
    tasks.value.indexOf(filteredTasks.value[index]);

  tasks.value[actualIndex].completed =
    !tasks.value[actualIndex].completed;
}



function openEdit(index) {
  const actualIndex =
    tasks.value.indexOf(filteredTasks.value[index]);

  editIndex.value = actualIndex;

  editTask.value = tasks.value[actualIndex].text;
  editPriority.value = tasks.value[actualIndex].priority;
  editDueDate.value = tasks.value[actualIndex].dueDate;

  editDialog.value = true;
}

function saveEdit() {
  if (editIndex.value === -1) return;

  tasks.value[editIndex.value].text = editTask.value;
  tasks.value[editIndex.value].priority = editPriority.value;
  tasks.value[editIndex.value].dueDate = editDueDate.value;

  editDialog.value = false;

  snackbarText.value = "Task Updated Successfully";
  snackbar.value = true;
}
function clearAll() {
  tasks.value = [];

  snackbarText.value = "All Tasks Cleared";
  snackbar.value = true;
}

function deleteCompleted() {
  tasks.value =
    tasks.value.filter(task => !task.completed);

  snackbarText.value = "Completed Tasks Deleted";
  snackbar.value = true;
}

const filteredTasks = computed(() => {

  let list = tasks.value;

  if (filter.value === "Completed") {
    list = list.filter(task => task.completed);
  }

  if (filter.value === "Pending") {
    list = list.filter(task => !task.completed);
  }

  if (search.value.trim()) {
    list = list.filter(task =>
      task.text
      .toLowerCase()
      .includes(search.value.toLowerCase())
    );
  }

  return list;

});

const totalTasks = computed(() => tasks.value.length);

const completedTasks = computed(() =>
  tasks.value.filter(task => task.completed).length
);

const pendingTasks = computed(() =>
  tasks.value.filter(task => !task.completed).length
);

const progress = computed(() => {
  const motivationalMessage = computed(() => {

  if(progress.value===100)
    return "🎉 Excellent! All Tasks Completed.";

  if(progress.value>=70)
    return "🔥 Great Progress! Keep Going.";

  if(progress.value>=40)
    return "💪 You're doing well.";

  return "🚀 Let's finish today's goals.";

});

  if (tasks.value.length === 0)
    return 0;

  return Math.round(
    (completedTasks.value /
      tasks.value.length) * 100
  );

});

watch(
  tasks,
  () => {
    localStorage.setItem(
      "tasks",
      JSON.stringify(tasks.value)
    );
  },
  { deep: true }
);
</script>

<template>
  <v-app :theme="darkMode ? 'dark' : 'light'">

    <v-container class="py-8">

      <v-card elevation="12" rounded="xl">

        <!-- Header -->

        <v-card-title class="header pa-6">

          <div class="d-flex justify-space-between align-center w-100">

            <div>

              <h1 class="text-h4 font-weight-bold">
                📝 Smart Task Manager
              </h1>

              <div class="text-subtitle-1">
                Organize your daily work efficiently
              </div>

            </div>

            <v-switch
              v-model="darkMode"
              color="yellow"
              inset
              label="Dark"
            />

          </div>

        </v-card-title>

        <v-card-text>

          <v-row class="mb-4">

            <v-col cols="12" md="4">

              <v-card
class="stat-card stat-blue"
elevation="0"
>

                <v-card-text class="text-center">

                  <div class="text-h5">
                    {{ totalTasks }}
                  </div>

                  <div>Total Tasks</div>

                </v-card-text>

              </v-card>

            </v-col>

            <v-col cols="12" md="4">

              <v-card
class="stat-card stat-green"
elevation="0"
>

                <v-card-text class="text-center">

                  <div class="text-h5">
                    {{ completedTasks }}
                  </div>

                  <div>Completed</div>

                </v-card-text>

              </v-card>

            </v-col>

            <v-col cols="12" md="4">

              <v-card
class="stat-card stat-orange"
elevation="0"
>

                <v-card-text class="text-center">

                  <div class="text-h5">
                    {{ pendingTasks }}
                  </div>

                  <div>Pending</div>

                </v-card-text>

              </v-card>

            </v-col>

          </v-row>

          <!-- Progress -->

          <!-- Progress -->

<div class="mb-5">

  <div class="d-flex justify-space-between mb-2">
    <strong>Progress</strong>
    <strong>{{ progress }}%</strong>
  </div>

  <v-progress-linear
    :model-value="progress"
    color="success"
    bg-color="grey-lighten-3"
    height="20"
    rounded
    striped
  >
    <template #default>
      <strong>{{ progress }}%</strong>
    </template>
  </v-progress-linear>

</div>


          <!-- Search -->

          <v-text-field
            v-model="search"
            prepend-inner-icon="mdi-magnify"
            label="Search Task"
            variant="outlined"
            class="mb-4"
          />
          <v-alert
class="mb-4"
type="success"
variant="tonal"
border="start"
>

{{ motivationalMessage }}

</v-alert>

          <!-- Add Task -->

          <v-row>

            <v-col cols="12" md="5">

              <v-text-field
                v-model="newTask"
                label="Task"
                prepend-inner-icon="mdi-pencil"
                variant="outlined"
                @keyup.enter="addTask"
              />

            </v-col>

            <v-col cols="12" md="3">

              <v-select
                v-model="priority"
                :items="['High','Medium','Low']"
                label="Priority"
                variant="outlined"
              />

            </v-col>

            <v-col cols="12" md="2">

              <v-text-field
                v-model="dueDate"
                type="date"
                label="Due Date"
                variant="outlined"
              />

            </v-col>

            <v-col cols="12" md="2">

              <v-btn
  color="deep-purple"
  size="large"
  block
  height="56"
  prepend-icon="mdi-plus-circle"
  @click="addTask"
>
  Add Task
</v-btn>

            </v-col>

          </v-row>

          <!-- Action Buttons -->

          <div class="my-4">

            <v-btn
              color="primary"
              class="mr-2"
              @click="filter='All'"
            >
              All
            </v-btn>

            <v-btn
              color="success"
              class="mr-2"
              @click="filter='Completed'"
            >
              Completed
            </v-btn>

            <v-btn
              color="warning"
              class="mr-2"
              @click="filter='Pending'"
            >
              Pending
            </v-btn>

            <v-btn
              color="red"
              class="mr-2"
              @click="clearAll"
            >
              Clear All
            </v-btn>

            <v-btn
              color="deep-orange"
              @click="deleteCompleted"
            >
              Delete Completed
            </v-btn>

          </div>

          <v-divider class="mb-4"/>
          <v-alert
            v-if="filteredTasks.length===0"
            type="info"
            variant="tonal"
          >
            No Tasks Found.
          </v-alert>

          <v-list>

            <v-list-item
              v-for="(task,index) in filteredTasks"
              :key="index"
              elevation="2"
class="task-card mb-4"
rounded="xl"
              
            >

              <template #prepend>

                <v-checkbox
                  :model-value="task.completed"
                  @click="toggleTask(index)"
                />

              </template>

              <v-list-item-title
                :style="{
                  textDecoration: task.completed ? 'line-through' : 'none'
                }"
              >
                {{ task.text }}
              </v-list-item-title>

              <v-list-item-subtitle>

                <div class="mt-2">

  <v-chip
    size="small"
    color="blue"
    prepend-icon="mdi-calendar"
    class="mr-2"
    variant="flat"
  >
    {{ task.dueDate || "No Due Date" }}
  </v-chip>

  <v-chip
    v-if="task.priority==='High'"
    color="red"
    size="small"
    prepend-icon="mdi-flag"
    variant="flat"
  >
    High
  </v-chip>

  <v-chip
    v-else-if="task.priority==='Medium'"
    color="orange"
    size="small"
    prepend-icon="mdi-flag"
    variant="flat"
  >
    Medium
  </v-chip>

  <v-chip
    v-else
    color="green"
    size="small"
    prepend-icon="mdi-flag"
    variant="flat"
  >
    Low
  </v-chip>

</div>

                

            

              </v-list-item-subtitle>

              <template #append>

                <v-btn
                  icon="mdi-pencil"
                  color="blue"
                  class="mr-2"
                  @click="openEdit(index)"
                />

                <v-btn
                  <v-btn
  icon="mdi-delete"
  color="red"
  variant="elevated"
  size="small"
  @click="deleteTask(index)"
/>
                  
                
                />

              </template>

            </v-list-item>

          </v-list>

        </v-card-text>

      </v-card>

    </v-container>

    <!-- Edit Dialog -->

    <v-dialog
      v-model="editDialog"
      max-width="500"
    >

      <v-card>

        <v-card-title>
          Edit Task
        </v-card-title>

        <v-card-text>

          <v-text-field
            v-model="editTask"
            label="Task"
          />

          <v-select
            v-model="editPriority"
            :items="['High','Medium','Low']"
            label="Priority"
          />

          <v-text-field
            v-model="editDueDate"
            type="date"
            label="Due Date"
          />

        </v-card-text>

        <v-card-actions>

          <v-spacer />

          <v-btn
            color="grey"
            @click="editDialog=false"
          >
            Cancel
          </v-btn>

          <v-btn
            color="primary"
            @click="saveEdit"
          >
            Save
          </v-btn>

        </v-card-actions>

      </v-card>

    </v-dialog>

    <!-- Snackbar -->

    <v-snackbar
      v-model="snackbar"
      timeout="2000"
      color="success"
    >
      {{ snackbarText }}
    </v-snackbar>

  </v-app>
</template>
<style>
.v-chip{

font-weight:700;

letter-spacing:.4px;

}

.v-list-item-title{

font-size:18px;

font-weight:700;

}

.v-list-item-subtitle{

margin-top:10px;

}
body{
  margin:0;
  font-family: "Segoe UI", Arial, sans-serif;
  background: linear-gradient(-45deg,#4facfe,#00f2fe,#667eea,#764ba2);
  background-size:400% 400%;
  animation:bgMove 12s ease infinite;
}

@keyframes bgMove{
  0%{background-position:0% 50%;}
  50%{background-position:100% 50%;}
  100%{background-position:0% 50%;}
}

.header{
  background:linear-gradient(90deg,#1976D2,#7B1FA2);
  color:white;
  border-radius:24px 24px 0 0;
}

.v-container{
  max-width:1200px;
}

.v-card{
  border-radius:24px !important;
  background:rgba(255,255,255,.90) !important;
  backdrop-filter:blur(15px);
  box-shadow:0 15px 40px rgba(0,0,0,.15)!important;
  transition:.35s;
}

.v-card:hover{
  transform:translateY(-5px);
}

.v-btn{
  text-transform:none;
  font-weight:700;
  border-radius:12px!important;
  transition:.3s;
}

.v-btn:hover{
  transform:scale(1.05);
}

.v-list-item{
  margin-bottom:14px;
  padding:18px;
  border-radius:18px!important;
  background:#fafafa;
  transition:.3s;
}

.v-list-item:hover{
  background:#eef6ff;
  transform:translateX(6px);
}

.v-progress-linear{
  border-radius:25px;
}

::-webkit-scrollbar{
  width:8px;
}

::-webkit-scrollbar-thumb{
  background:#1976D2;
  border-radius:10px;
}

::-webkit-scrollbar-track{
  background:#ececec;
}
/* Premium Statistics Cards */

.stat-card{

color:white!important;

border-radius:22px!important;

padding:8px;

transition:.35s;

box-shadow:0 10px 30px rgba(0,0,0,.18);

}

.stat-card:hover{

transform:translateY(-8px) scale(1.02);

}

.stat-blue{

background:linear-gradient(135deg,#2196F3,#1565C0)!important;

}

.stat-green{

background:linear-gradient(135deg,#00C853,#2E7D32)!important;

}

.stat-orange{

background:linear-gradient(135deg,#FF9800,#EF6C00)!important;

}
/* ---------- Premium Buttons ---------- */

.v-btn{

transition:.35s;

font-weight:700;

letter-spacing:.5px;

}

.v-btn:hover{

transform:translateY(-4px);

box-shadow:0 10px 25px rgba(0,0,0,.25);

}

/* ---------- Premium Task Card ---------- */

.v-list-item{

border-left:5px solid #1976D2;

}

/* ---------- Progress ---------- */

.v-progress-linear{

overflow:hidden;

border-radius:30px;

}

/* ---------- Premium Task Card ---------- */

.task-card{

background:white;

border-left:6px solid #1976D2;

border-radius:18px!important;

box-shadow:0 10px 25px rgba(0,0,0,.08);

transition:.35s;

padding:10px;

}

.task-card:hover{

transform:translateY(-5px);

box-shadow:0 18px 35px rgba(25,118,210,.18);

background:#f9fcff;

}

.v-list-item-title{

font-size:18px;

font-weight:700;

}

.v-list-item-subtitle{

margin-top:10px;

opacity:.9;

}

.v-checkbox{

margin-right:8px;

}
</style>








