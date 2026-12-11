<template>
  <section class="border-b border-glass py-section">
    <BaseSection>
      <div class="col-span-12 lg:col-span-7 lg:col-start-4">
        <div class="glass rounded-lg p-6 sm:p-8">
          <!-- No usable link: explain what this page is for. -->
          <template v-if="!requestRef">
            <h1 class="text-2xl font-semibold text-fez-50">Request status</h1>
            <p class="mt-3 text-sm leading-relaxed text-fez-400">
              This page shows the state of a demo request. Open the link from your confirmation
              email — it carries the token for this request.
            </p>
            <p class="mt-3 text-sm leading-relaxed text-fez-500">
              Did not request a demo yet?
              <NuxtLink to="/#request-demo" class="text-fez-200 underline underline-offset-4">
                Use the form
              </NuxtLink>.
            </p>
          </template>

          <!-- Invitation: create the account. -->
          <template v-else-if="invite">
            <p class="text-xs uppercase tracking-wide text-fez-500">Invitation</p>
            <h1 class="mt-2 text-2xl font-semibold text-fez-50">Create your account</h1>
            <p class="mt-3 text-sm leading-relaxed text-fez-400">
              Access is approved for <span class="text-fez-200">{{ email }}</span>. Choose a password
              and the account is ready.
            </p>

            <div v-if="inviteDone" role="status" class="mt-6 rounded-md border border-rs-500/40 bg-rs-500/10 px-4 py-3">
              <p class="text-sm text-rs-200">
                Account created. You can sign in to the FEZtool app with {{ email }}.
              </p>
            </div>

            <form v-else novalidate class="mt-6 space-y-5" @submit.prevent="accept">
              <div>
                <label for="account-password" class="field-label">Password</label>
                <input
                  id="account-password"
                  v-model="password"
                  type="password"
                  autocomplete="new-password"
                  class="field"
                  placeholder="At least 10 characters"
                  :aria-invalid="showErrors && !passwordValid"
                />
                <p v-if="showErrors && !passwordValid" class="mt-1.5 text-xs text-cc-300">
                  Use at least 10 characters.
                </p>
              </div>
              <div>
                <label for="account-password-confirm" class="field-label">Repeat password</label>
                <input
                  id="account-password-confirm"
                  v-model="passwordConfirm"
                  type="password"
                  autocomplete="new-password"
                  class="field"
                  :aria-invalid="showErrors && password !== passwordConfirm"
                />
                <p v-if="showErrors && password !== passwordConfirm" class="mt-1.5 text-xs text-cc-300">
                  The two passwords differ.
                </p>
              </div>

              <p v-if="errorMessage" role="alert" class="rounded-md border border-cc-500/40 bg-cc-500/10 px-3 py-2 text-xs text-cc-200">
                {{ errorMessage }}
              </p>

              <BaseButton type="submit" :disabled="busy">
                {{ busy ? "Creating…" : "Create account" }}
              </BaseButton>
            </form>
          </template>

          <!-- Status view (also hosts the confirm-email action). -->
          <template v-else>
            <p class="text-xs uppercase tracking-wide text-fez-500">Request {{ requestRef }}</p>

            <div v-if="loading" class="mt-4 text-sm text-fez-400">Loading…</div>

            <template v-else-if="status">
              <div class="mt-2 flex flex-wrap items-center gap-3">
                <h1 class="text-2xl font-semibold text-fez-50">{{ headline }}</h1>
                <span class="rounded-full border px-3 py-1 text-xs" :class="chipClass">
                  {{ status.status.replace("_", " ") }}
                </span>
              </div>

              <p class="mt-3 text-sm leading-relaxed text-fez-400">{{ status.next_step }}</p>

              <dl class="mt-6 grid gap-3 text-sm sm:grid-cols-2">
                <div v-if="status.university">
                  <dt class="text-fez-500">Institution</dt>
                  <dd class="text-fez-200">{{ status.university }}</dd>
                </div>
                <div>
                  <dt class="text-fez-500">Email confirmed</dt>
                  <dd class="text-fez-200">{{ status.mailbox_verified ? "Yes" : "Not yet" }}</dd>
                </div>
                <div>
                  <dt class="text-fez-500">Submitted</dt>
                  <dd class="text-fez-200">{{ submittedAt }}</dd>
                </div>
                <div v-if="status.can_reapply_at">
                  <dt class="text-fez-500">Can apply again</dt>
                  <dd class="text-fez-200">{{ reapplyAt }}</dd>
                </div>
              </dl>

              <!-- Mailbox proof: the one action the requester must take. -->
              <div
                v-if="verifyToken && status.status === 'submitted'"
                class="mt-8 rounded-md border border-glass bg-fez-950/40 p-4"
              >
                <p class="text-sm text-fez-300">Confirm this address to continue.</p>
                <div class="mt-3">
                  <BaseButton :disabled="busy" @click="verify">
                    {{ busy ? "Confirming…" : "Confirm my email" }}
                  </BaseButton>
                </div>
              </div>

              <div v-if="status.fast_track_candidate && status.status === 'pending'" class="mt-8 text-xs text-fez-500">
                Your institution is on the fast-track list; the daily limit for it was reached, so a
                person will review this request.
              </div>

              <p v-if="errorMessage" role="alert" class="mt-6 rounded-md border border-cc-500/40 bg-cc-500/10 px-3 py-2 text-xs text-cc-200">
                {{ errorMessage }}
              </p>
            </template>

            <div v-else class="mt-4">
              <p class="text-sm leading-relaxed text-fez-400">
                {{ errorMessage || "This link is not valid any more." }}
              </p>
              <p class="mt-3 text-sm text-fez-500">
                Request a new one from the
                <NuxtLink to="/#request-demo" class="text-fez-200 underline underline-offset-4">form</NuxtLink>,
                or write to
                <a href="mailto:info@feztool.com" class="text-fez-200 underline underline-offset-4">info@feztool.com</a>.
              </p>
            </div>
          </template>
        </div>
      </div>
    </BaseSection>
  </section>
</template>

<script setup lang="ts">
usePageSeo({
  path: "/request",
  title: "Your FEZtool request",
  description: "Status, email confirmation and account creation for a FEZtool demo request.",
});

// A tokenized page must never be indexed or shared by a crawler.
useHead({ meta: [{ name: "robots", content: "noindex, nofollow" }] });

interface RequestStatus {
  public_ref: string;
  status: string;
  next_step: string;
  submitted_at: string;
  mailbox_verified: boolean;
  fast_track_candidate: boolean;
  university: string | null;
  invitation_open: boolean;
  can_reapply_at: string | null;
}

const apiBase = (useRuntimeConfig().public as unknown as Record<string, string>).fezsaasUrl;
const route = useRoute();

const requestRef = computed(() => (route.query.ref as string) || "");
const statusToken = computed(() => (route.query.t as string) || "");
const verifyToken = computed(() => (route.query.v as string) || "");
const invite = computed(() => (route.query.invite as string) || "");

const loading = ref(false);
const busy = ref(false);
const status = ref<RequestStatus | null>(null);
const email = ref("");
const errorMessage = ref("");
const showErrors = ref(false);
const password = ref("");
const passwordConfirm = ref("");
const inviteDone = ref(false);

const passwordValid = computed(() => password.value.length >= 10);

const headline = computed(() => {
  switch (status.value?.status) {
    case "auto_approved":
    case "approved":
      return "You are approved";
    case "provisioned":
      return "Your account is active";
    case "pending":
      return "Under review";
    case "submitted":
      return "One step left";
    case "rejected":
      return "Not approved";
    case "expired":
      return "This link expired";
    case "revoked":
      return "Access revoked";
    default:
      return "Your request";
  }
});

const chipClass = computed(() => {
  const tone = status.value?.status;
  if (tone === "approved" || tone === "auto_approved" || tone === "provisioned") {
    return "border-rs-500/40 bg-rs-500/10 text-rs-200";
  }
  if (tone === "pending" || tone === "rejected") {
    return "border-cc-500/40 bg-cc-500/10 text-cc-200";
  }
  return "border-glass-strong bg-fez-950/40 text-fez-300";
});

const submittedAt = computed(() =>
  status.value ? new Date(status.value.submitted_at).toLocaleString() : ""
);
const reapplyAt = computed(() =>
  status.value?.can_reapply_at ? new Date(status.value.can_reapply_at).toLocaleDateString() : ""
);

const load = async () => {
  if (!ref.value || !statusToken.value) return;
  loading.value = true;
  errorMessage.value = "";
  try {
    status.value = await $fetch<RequestStatus>(
      `${apiBase}/v1/requests/${encodeURIComponent(requestRef.value)}`,
      { params: { t: statusToken.value } }
    );
  } catch (error: unknown) {
    status.value = null;
    const data = (error as { data?: { error?: { message?: string } } })?.data;
    errorMessage.value = data?.error?.message ?? "This link is not valid any more.";
  } finally {
    loading.value = false;
  }
};

const verify = async () => {
  busy.value = true;
  errorMessage.value = "";
  try {
    status.value = await $fetch<RequestStatus>(
      `${apiBase}/v1/requests/${encodeURIComponent(requestRef.value)}/verify`,
      { method: "POST", body: { token: verifyToken.value } }
    );
    // Drop the one-time token from the address bar so a refresh cannot replay it.
    const query = { ...route.query };
    delete query.v;
    await navigateTo({ path: route.path, query }, { replace: true });
  } catch (error: unknown) {
    const data = (error as { data?: { error?: { message?: string } } })?.data;
    errorMessage.value = data?.error?.message ?? "We could not confirm this address.";
  } finally {
    busy.value = false;
  }
};

const accept = async () => {
  showErrors.value = true;
  if (!passwordValid.value || password.value !== passwordConfirm.value) return;

  busy.value = true;
  errorMessage.value = "";
  try {
    const user = await $fetch<{ email: string }>(
      `${apiBase}/v1/requests/${encodeURIComponent(requestRef.value)}/accept`,
      { method: "POST", body: { token: invite.value, password: password.value } }
    );
    email.value = user.email;
    inviteDone.value = true;
  } catch (error: unknown) {
    const data = (error as { data?: { error?: { message?: string } } })?.data;
    errorMessage.value = data?.error?.message ?? "We could not create the account.";
  } finally {
    busy.value = false;
  }
};

onMounted(load);
</script>
