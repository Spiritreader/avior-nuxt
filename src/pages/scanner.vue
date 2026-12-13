<template>
  <div>
    <v-row class="mb-6 mt-10" justify="center" no-gutters v-if="loading">
      <v-progress-circular :size="150" :width="20" color="indigo-lighten-2" indeterminate></v-progress-circular>
    </v-row>
    <v-row class="mb-6" justify="start" no-gutters v-else-if="fetchError">
      <p>No client reachable to marshal database operations</p>
    </v-row>
    <v-card v-else flat>
      <v-card-text>
        Persistent directory scans (the former avior-dis). Each definition runs on its
        fixed executing instance only — manually here, or by its cron schedule. The same
        definition never runs twice at the same time.
      </v-card-text>

      <v-alert v-if="errorMessage" type="error" variant="tonal" density="compact" class="mx-4 mb-4" closable @click:close="errorMessage = ''">
        {{ errorMessage }}
      </v-alert>
      <v-alert v-if="notice" type="success" variant="tonal" density="compact" class="mx-4 mb-4" closable @click:close="notice = ''">
        {{ notice }}
      </v-alert>

      <v-row class="px-4 mb-2" align="center">
        <v-btn @click="openCreate" color="indigo-lighten-2" variant="outlined">
          <v-icon class="mr-2">mdi-plus</v-icon>New scan job
        </v-btn>
        <v-spacer></v-spacer>
        <v-btn @click="refreshAll" variant="text" icon :loading="refreshing">
          <v-icon>mdi-refresh</v-icon>
        </v-btn>
      </v-row>

      <v-data-table
        :headers="headers"
        :items="scanJobs"
        item-value="ID"
        density="comfortable"
        class="mx-4"
      >
        <template v-slot:item.path="{ item }">
          <span class="code-font text-caption">{{ item.Path }}</span>
          <v-chip v-if="item.DeleteIgnored" size="x-small" color="orange" variant="tonal" class="ml-2">delete .INFO.log</v-chip>
        </template>
        <template v-slot:item.executing="{ item }">
          {{ clientName(item.ExecutingClientID) }}
        </template>
        <template v-slot:item.targets="{ item }">
          {{ item.TargetClientIDs.map(clientName).join(", ") }}
        </template>
        <template v-slot:item.schedule="{ item }">
          <span v-if="item.Cron" class="code-font">{{ item.Cron }}</span>
          <span v-else class="text-medium-emphasis">manual only</span>
        </template>
        <template v-slot:item.enabled="{ item }">
          <v-chip :color="item.Enabled ? 'green' : 'grey'" size="small" variant="tonal">
            {{ item.Enabled ? "active" : "paused" }}
          </v-chip>
        </template>
        <template v-slot:item.lastRun="{ item }">
          <template v-if="lastRun(item.ID)">
            <v-chip :color="statusColor(lastRun(item.ID)!.Status)" size="small" variant="tonal">
              {{ lastRun(item.ID)!.Status }}
            </v-chip>
            <div class="text-caption text-medium-emphasis">{{ formatDate(lastRun(item.ID)!.StartedAt) }}</div>
          </template>
          <span v-else class="text-medium-emphasis">never</span>
        </template>
        <template v-slot:item.filetypes="{ item }">
          <span class="code-font">{{ (item.Filetypes || []).join(", ") }}</span>
        </template>
        <template v-slot:item.actions="{ item }">
          <v-btn variant="text" size="small" color="indigo-lighten-2" :loading="runningId === item.ID"
            :disabled="runningId === item.ID" @click="runNow(item)">
            <v-icon start>mdi-play</v-icon>Run
          </v-btn>
          <v-btn variant="text" size="small" @click="toggleEnabled(item)">
            {{ item.Enabled ? "Pause" : "Activate" }}
          </v-btn>
          <v-btn variant="text" size="small" @click="openEdit(item)">Edit</v-btn>
          <v-btn variant="text" size="small" color="red-lighten-2" @click="removeJob(item)">Delete</v-btn>
        </template>
      </v-data-table>
      <v-alert v-if="scanJobs.length === 0" type="info" variant="tonal" density="compact" class="ma-4">
        No scan jobs defined yet.
      </v-alert>

      <v-card-title class="mt-6">Recent runs</v-card-title>
      <v-data-table
        :headers="runHeaders"
        :items="runs"
        item-value="ID"
        density="comfortable"
        class="mx-4 mb-4"
      >
        <template v-slot:item.StartedAt="{ item }">{{ formatDate(item.StartedAt) }}</template>
        <template v-slot:item.Status="{ item }">
          <v-chip :color="statusColor(item.Status)" size="small" variant="tonal">{{ item.Status }}</v-chip>
        </template>
        <template v-slot:item.counts="{ item }">
          found {{ item.Found }} · inserted {{ item.Inserted }} · exists {{ item.SkippedExists }} ·
          ignored {{ item.SkippedIgnored }} · deleted info.log {{ item.DeletedIgnored || 0 }} · too new {{ item.SkippedTooNew }}
        </template>
        <template v-slot:item.Distribution="{ item }">
          {{ distributionText(item) }}
        </template>
        <template v-slot:item.Error="{ item }">
          <span v-if="item.Error" class="text-error text-caption">{{ item.Error }}</span>
          <span v-else class="text-medium-emphasis">—</span>
        </template>
      </v-data-table>
    </v-card>

    <!-- Create / edit -->
    <v-dialog v-model="dialog" max-width="640" persistent scrollable>
      <v-card class="d-flex flex-column" style="max-height: 92vh">
        <v-card-title>{{ editingId ? "Edit scan job" : "New scan job" }}</v-card-title>
        <v-card-text ref="cardText" class="flex-grow-1 overflow-y-auto px-6 pt-2">
          <v-form ref="form" @submit.prevent="save">
            <v-row dense>
              <v-col cols="12">
                <v-text-field label="Name" variant="outlined" required v-model="draft.Name"></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-text-field label="Path (as seen by the executing instance)" variant="outlined" required
                  hint="e.g. /recording_pool/recording — top level only, not recursive" persistent-hint
                  v-model="draft.Path"></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-select label="Executing instance (fixed)" variant="outlined" required
                  :items="clientItems" item-title="Name" item-value="ID" v-model="draft.ExecutingClientID"></v-select>
              </v-col>
              <v-col cols="12">
                <v-select label="Target clients (jobs are distributed evenly)" variant="outlined" required multiple
                  chips :items="clientItems" item-title="Name" item-value="ID" v-model="draft.TargetClientIDs"></v-select>
              </v-col>
              <v-col cols="12">
                <v-text-field label="Filetypes (comma separated)" variant="outlined" v-model="filetypesText"></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-text-field label="Ignored filetypes (comma separated)" variant="outlined"
                  hint="A file is skipped when <file>.<suffix> exists beside it" persistent-hint
                  v-model="ignoredText"></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-text-field label="Minimum age in days" variant="outlined" type="number" min="0"
                  v-model.number="draft.MinAgeDays"></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-checkbox label="Delete sidecar files (e.g. *.INFO.log) before adding jobs" color="indigo-lighten-2"
                  hint="Instead of skipping a recording whose ignored sidecar exists, delete the sidecar so the recording is queued" persistent-hint
                  v-model="draft.DeleteIgnored"></v-checkbox>
              </v-col>
              <v-col cols="12">
                <v-text-field label="Cron expression (optional, empty = manual only)" variant="outlined"
                  hint="minute hour day-of-month month day-of-week — e.g. 0 3 * * * daily 03:00 · */15 * * * * every 15 min · 0 3 * * 1 Mondays 03:00"
                  persistent-hint v-model="draft.Cron"></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-switch label="Enabled (cron active; manual start always possible)" color="indigo-lighten-2"
                  v-model="draft.Enabled"></v-switch>
              </v-col>
            </v-row>
          </v-form>
          <v-alert v-if="formError" type="error" variant="tonal" density="compact" class="mt-4">{{ formError }}</v-alert>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn variant="text" @click="dialog = false">Cancel</v-btn>
          <v-btn variant="text" color="indigo-lighten-2" :loading="saving" @click="save">Save</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, onUnmounted, reactive, ref } from "vue";
import { del, get, post, put, HttpError } from "@/api/http";
import { useClientResolution } from "@/composables/useClientResolution";
import type { DaemonClient, ScanJob, ScanRun } from "@/types";

const { resolveAnyAddress, fetchClients, resolveClient } = useClientResolution();

const loading = ref(true);
const fetchError = ref(false);
const refreshing = ref(false);
const url = ref("");
const clients = ref<DaemonClient[]>([]);
const scanJobs = ref<ScanJob[]>([]);
const runs = ref<ScanRun[]>([]);
const errorMessage = ref("");
const notice = ref("");
const runningId = ref("");

const headers = [
  { title: "Name", key: "Name" },
  { title: "Path", key: "path" },
  { title: "Executes on", key: "executing" },
  { title: "Targets", key: "targets" },
  { title: "Filetypes", key: "filetypes" },
  { title: "Cron", key: "schedule" },
  { title: "Status", key: "enabled" },
  { title: "Last run", key: "lastRun" },
  { title: "Actions", key: "actions", sortable: false },
];
const runHeaders = [
  { title: "Started", key: "StartedAt" },
  { title: "Job", key: "ScanJobName" },
  { title: "Trigger", key: "Trigger" },
  { title: "Status", key: "Status" },
  { title: "Counts", key: "counts", sortable: false },
  { title: "Distribution", key: "Distribution", sortable: false },
  { title: "Error", key: "Error", sortable: false },
];

const clientItems = computed(() => clients.value.map((c) => ({ ID: c.ID, Name: c.Name })));
const clientById = computed(() => new Map(clients.value.map((c) => [c.ID, c.Name])));
function clientName(id: string): string {
  return clientById.value.get(id) ?? id;
}
function lastRun(jobId: string): ScanRun | undefined {
  return runs.value.find((r) => r.ScanJobID === jobId);
}
function statusColor(status: string): string {
  switch (status) {
    case "ok": return "green";
    case "running": return "indigo-lighten-2";
    case "error": return "red";
    default: return "grey";
  }
}
function formatDate(value: string): string {
  const d = new Date(value);
  return Number.isNaN(d.getTime()) ? value : d.toLocaleString("de-DE");
}
function distributionText(run: ScanRun): string {
  const dist = run.Distribution || {};
  const entries = Object.entries(dist);
  return entries.length ? entries.map(([k, v]) => `${k}=${v}`).join(", ") : "—";
}

/* ------------------------------------------------------------- data loading */

async function refreshAll() {
  refreshing.value = true;
  try {
    scanJobs.value = (await get<ScanJob[]>(`${url.value}/scan-jobs/`)) || [];
    runs.value = (await get<ScanRun[]>(`${url.value}/scan-runs/?limit=100`)) || [];
  } catch (e) {
    console.error(e);
    errorMessage.value = "Could not load scan jobs.";
  } finally {
    refreshing.value = false;
  }
}

async function refresh() {
  loading.value = true;
  try {
    const resolution = await resolveAnyAddress();
    url.value = resolution.address;
    clients.value = (await get<DaemonClient[]>(`${url.value}/clients/`)) || [];
    await refreshAll();
  } catch (e) {
    console.error(e);
    fetchError.value = true;
  } finally {
    loading.value = false;
  }
}

/* ------------------------------------------------------------------- dialog */

const dialog = ref(false);
const cardText = ref<any>(null);
const saving = ref(false);
const editingId = ref("");
const formError = ref("");
const filetypesText = ref("ts, mpg, mkv");
const ignoredText = ref("INFO.log");
interface Draft {
  Name: string;
  Path: string;
  ExecutingClientID: string;
  TargetClientIDs: string[];
  MinAgeDays: number;
  DeleteIgnored: boolean;
  Cron: string;
  Enabled: boolean;
}
const draft = reactive<Draft>({
  Name: "",
  Path: "/recording_pool/recording",
  ExecutingClientID: "",
  TargetClientIDs: [],
  MinAgeDays: 0,
  DeleteIgnored: false,
  Cron: "",
  Enabled: true,
});

function openCreate() {
  editingId.value = "";
  formError.value = "";
  draft.Name = "";
  draft.Path = "/recording_pool/recording";
  draft.ExecutingClientID = clients.value[0]?.ID ?? "";
  draft.TargetClientIDs = [];
  draft.MinAgeDays = 0;
  draft.DeleteIgnored = false;
  draft.Cron = "";
  draft.Enabled = true;
  filetypesText.value = "ts, mpg, mkv";
  ignoredText.value = "INFO.log";
  dialog.value = true;
}

function openEdit(job: ScanJob) {
  editingId.value = job.ID;
  formError.value = "";
  draft.Name = job.Name;
  draft.Path = job.Path;
  draft.ExecutingClientID = job.ExecutingClientID;
  draft.TargetClientIDs = [...(job.TargetClientIDs || [])];
  draft.MinAgeDays = job.MinAgeDays || 0;
  draft.DeleteIgnored = !!job.DeleteIgnored;
  draft.Cron = job.Cron || "";
  draft.Enabled = job.Enabled;
  filetypesText.value = (job.Filetypes || []).join(", ");
  ignoredText.value = (job.IgnoredFiletypes || []).join(", ");
  dialog.value = true;
}


function errorDetail(e: HttpError): string {
  const body = (e.body || "").trim();
  if (!body) return "check name, path, executing instance, target clients and cron syntax";
  try {
    const parsed = JSON.parse(body);
    if (typeof parsed === "string" && parsed) return parsed;
  } catch { /* plain text body */ }
  return body;
}


function scrollCardToBottom() {
  requestAnimationFrame(() => {
    const el = cardText.value?.$el as HTMLElement | undefined;
    if (el) el.scrollTop = el.scrollHeight;
  });
}

function splitList(text: string): string[] {
  return text.split(",").map((s) => s.trim()).filter(Boolean);
}

async function save() {
  formError.value = "";
  if (!draft.Name.trim() || !draft.Path.trim() || !draft.ExecutingClientID || draft.TargetClientIDs.length === 0) {
    formError.value = "Name, path, executing instance and at least one target client are required.";
    scrollCardToBottom();
    return;
  }
  const payload = {
    ID: editingId.value,
    Name: draft.Name.trim(),
    Path: draft.Path.trim(),
    ExecutingClientID: draft.ExecutingClientID,
    TargetClientIDs: [...draft.TargetClientIDs],
    Filetypes: splitList(filetypesText.value),
    IgnoredFiletypes: splitList(ignoredText.value),
    MinAgeDays: Number(draft.MinAgeDays) || 0,
    DeleteIgnored: !!draft.DeleteIgnored,
    Cron: draft.Cron.trim(),
    Enabled: draft.Enabled,
  };
  saving.value = true;
  try {
    if (editingId.value) {
      await put(`${url.value}/scan-jobs/`, payload);
    } else {
      await post(`${url.value}/scan-jobs/`, payload);
    }
    dialog.value = false;
    notice.value = editingId.value ? "Scan job updated." : "Scan job created.";
    await refreshAll();
  } catch (e) {
    console.error(e);
    formError.value = e instanceof HttpError
      ? `Saving failed (HTTP ${e.status}): ${errorDetail(e)}`
      : "Saving failed. Check the executing instance's main.log for details.";
    scrollCardToBottom();
  } finally {
    saving.value = false;
  }
}

/* ------------------------------------------------------------------ actions */

async function toggleEnabled(job: ScanJob) {
  try {
    await put(`${url.value}/scan-jobs/`, { ...job, Enabled: !job.Enabled });
    await refreshAll();
  } catch (e) {
    console.error(e);
    errorMessage.value = `Could not change state of ${job.Name}.`;
  }
}

async function removeJob(job: ScanJob) {
  try {
    await del(`${url.value}/scan-jobs/${job.ID}/`);
    notice.value = `Scan job ${job.Name} deleted.`;
    await refreshAll();
  } catch (e) {
    console.error(e);
    errorMessage.value = `Could not delete ${job.Name}.`;
  }
}

async function runNow(job: ScanJob) {
  errorMessage.value = "";
  runningId.value = job.ID;
  try {
    // A manual start must reach the executing instance itself.
    const registry = await fetchClients();
    const entry = registry.find((c) => c.Name === clientName(job.ExecutingClientID));
    if (!entry) {
      errorMessage.value = `Executing instance ${clientName(job.ExecutingClientID)} is not in the client registry.`;
      return;
    }
    const resolved = await resolveClient(entry);
    if (!resolved.Reachable) {
      errorMessage.value = `Executing instance ${entry.Name} is not reachable.`;
      return;
    }
    await post(`${resolved.Address}/scan-jobs/${job.ID}/run/`, {}, 10000);
    notice.value = `${job.Name} started on ${entry.Name}.`;
    await refreshAll();
  } catch (e) {
    console.error(e);
    errorMessage.value = `Start of ${job.Name} was rejected (wrong instance, already running, or daemon error). See the executing instance's main.log.`;
    await refreshAll();
  } finally {
    runningId.value = "";
  }
}

/* --------------------------------------------------------------------- poll */

let pollTimer: ReturnType<typeof setInterval> | undefined;
onMounted(async () => {
  await refresh();
  pollTimer = setInterval(() => {
    if (runs.value.some((r) => r.Status === "running")) {
      void refreshAll();
    }
  }, 5000);
});
onUnmounted(() => {
  if (pollTimer) clearInterval(pollTimer);
});
</script>

<style scoped>
.code-font {
  font-family: monospace;
}
</style>
