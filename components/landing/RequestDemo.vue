<template>
  <section id="request-demo" class="border-b border-glass py-section">
    <BaseSection class="gap-y-12">
      <div class="col-span-12 lg:col-span-5">
        <BaseHeading>
          Request a demo
          <template #lead>
            Planning to use FEZrs in a course, a research group or a production workflow? Tell us about your
            data and goals, and we will walk you through the tools that fit.
          </template>
        </BaseHeading>
        <p class="mt-6 text-sm text-fez-500">
          You can also write to
          <a :href="`mailto:${contactEmail}`" class="text-fez-200 underline underline-offset-4">{{ contactEmail }}</a>.
        </p>
        <ul class="mt-6 space-y-3 text-sm text-fez-400">
          <li class="flex gap-3">
            <CheckIcon class="mt-0.5 shrink-0 text-fez-300" aria-hidden="true" />
            <span>Confirmed university addresses on our <span class="text-fez-200">fast-track list</span> skip the queue.</span>
          </li>
          <li class="flex gap-3">
            <CheckIcon class="mt-0.5 shrink-0 text-fez-300" aria-hidden="true" />
            <span>You get one link to confirm your address and one to follow the status — no account needed.</span>
          </li>
          <li class="flex gap-3">
            <CheckIcon class="mt-0.5 shrink-0 text-fez-300" aria-hidden="true" />
            <span>The hosted demo is what we grant access to; FEZrs itself stays open source and free.</span>
          </li>
        </ul>
      </div>

      <div class="col-span-12 lg:col-span-6 lg:col-start-7">
        <div class="glass rounded-lg p-6 sm:p-8">
          <div v-if="submitted" role="status" class="py-6">
            <CheckIcon class="text-4xl text-fez-50" aria-hidden="true" />
            <h3 class="mt-4 text-xl font-semibold text-fez-50">Check your inbox</h3>
            <p class="mt-2 text-sm leading-relaxed text-fez-400">
              We sent a confirmation link to
              <span class="text-fez-200">{{ submittedEmail }}</span>. Open it to prove the address;
              the same email contains a link that shows the status at any time.
            </p>
            <p class="mt-3 text-sm leading-relaxed text-fez-500">
              Nothing in your inbox? Check the spam folder, or write to
              <a :href="`mailto:${contactEmail}`" class="text-fez-200 underline underline-offset-4">{{ contactEmail }}</a>.
            </p>
            <div class="mt-6">
              <BaseButton variant="ghost" @click="reset">Send another request</BaseButton>
            </div>
          </div>

          <form v-else novalidate class="space-y-5" @submit.prevent="submit">
            <div class="grid gap-5 sm:grid-cols-2">
              <div>
                <label for="demo-name" class="field-label">Name</label>
                <input
                  id="demo-name"
                  v-model.trim="name"
                  type="text"
                  autocomplete="name"
                  class="field"
                  placeholder="Ada Lovelace"
                  :aria-invalid="showErrors && !nameValid"
                  aria-describedby="demo-name-error"
                />
                <p v-if="showErrors && !nameValid" id="demo-name-error" class="mt-1.5 text-xs text-cc-300">
                  Enter your name.
                </p>
              </div>
              <div>
                <label for="demo-email" class="field-label">Email</label>
                <input
                  id="demo-email"
                  v-model.trim="email"
                  type="email"
                  autocomplete="email"
                  class="field"
                  placeholder="name@university.edu"
                  :aria-invalid="showErrors && !emailValid"
                  aria-describedby="demo-email-error"
                />
                <p v-if="showErrors && !emailValid" id="demo-email-error" class="mt-1.5 text-xs text-cc-300">
                  Enter an email address like name@example.com.
                </p>
              </div>
            </div>

            <div class="grid gap-5 sm:grid-cols-2">
              <div>
                <label for="demo-org" class="field-label">Organization</label>
                <input
                  id="demo-org"
                  v-model.trim="organization"
                  type="text"
                  autocomplete="organization"
                  class="field"
                  placeholder="University, lab or company"
                  :aria-invalid="showErrors && !organization"
                  aria-describedby="demo-org-error"
                />
                <p v-if="showErrors && !organization" id="demo-org-error" class="mt-1.5 text-xs text-cc-300">
                  Enter your organization.
                </p>
              </div>
              <div>
                <label for="demo-role" class="field-label">I am a</label>
                <select id="demo-role" v-model="role" class="field">
                  <option value="">Prefer not to say</option>
                  <option value="student">Student</option>
                  <option value="phd">PhD researcher</option>
                  <option value="faculty">Faculty</option>
                  <option value="researcher">Researcher</option>
                  <option value="industry">Industry / company</option>
                  <option value="other">Other</option>
                </select>
              </div>
            </div>

            <div>
              <label for="demo-message" class="field-label">
                What would you like to see? <span class="text-fez-500">(optional)</span>
              </label>
              <textarea
                id="demo-message"
                v-model.trim="message"
                rows="3"
                class="field resize-y"
                placeholder="Sensors, study area, the analysis you have in mind"
              />
            </div>

            <!-- Honeypot: hidden from people, irresistible to bots. -->
            <div class="sr-only" aria-hidden="true">
              <label for="demo-website">Website</label>
              <input id="demo-website" v-model="website" type="text" tabindex="-1" autocomplete="off" />
            </div>

            <label class="flex items-start gap-3 text-xs leading-relaxed text-fez-400">
              <input
                v-model="consent"
                type="checkbox"
                class="mt-0.5 h-4 w-4 rounded border-glass bg-fez-950/60"
                :aria-invalid="showErrors && !consent"
              />
              <span>
                FEZtool may store these details to handle this request and contact me about it.
                Nothing else is shared.
              </span>
            </label>

            <p v-if="errorMessage" role="alert" class="rounded-md border border-cc-500/40 bg-cc-500/10 px-3 py-2 text-xs text-cc-200">
              {{ errorMessage }}
            </p>

            <div class="flex flex-wrap items-center gap-4">
              <BaseButton type="submit" :disabled="submitting">
                {{ submitting ? "Sending…" : "Request a demo" }}
              </BaseButton>
              <span class="text-xs text-fez-500">A confirmation email follows immediately.</span>
            </div>
          </form>
        </div>
      </div>
    </BaseSection>
  </section>
</template>

<script setup lang="ts">
import CheckIcon from "~icons/material-symbols-light/check-circle-outline";

// The only form on this site that talks to a server. It posts to FEZSaaS, which
// stores the request and sends the confirmation link. Everything else on the page
// stays static. See AGENTS.md for the rule.
const contactEmail = "info@feztool.com";
const CONSENT_VERSION = "2026-11";

const apiBase = (useRuntimeConfig().public as unknown as Record<string, string>).fezsaasUrl;

const name = ref("");
const email = ref("");
const organization = ref("");
const role = ref("");
const message = ref("");
const consent = ref(false);
const website = ref(""); // honeypot
const showErrors = ref(false);
const submitting = ref(false);
const submitted = ref(false);
const submittedEmail = ref("");
const errorMessage = ref("");

const emailValid = computed(() => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value));
const nameValid = computed(() => name.value.length >= 2);
const formValid = computed(
  () => emailValid.value && nameValid.value && organization.value.length >= 2 && consent.value
);

const submit = async () => {
  showErrors.value = true;
  errorMessage.value = "";
  if (!formValid.value) return;

  submitting.value = true;
  try {
    await $fetch(`${apiBase}/v1/requests`, {
      method: "POST",
      body: {
        email: email.value,
        name: name.value,
        organization: organization.value,
        applicant_role: role.value || null,
        use_case: message.value || null,
        consent_version: CONSENT_VERSION,
        website: website.value,
      },
    });
    submittedEmail.value = email.value;
    submitted.value = true;
  } catch (error: unknown) {
    const data = (error as { data?: { error?: { message?: string } } })?.data;
    errorMessage.value =
      data?.error?.message ??
      "We could not send the request. Please try again, or write to info@feztool.com.";
  } finally {
    submitting.value = false;
  }
};

const reset = () => {
  submitted.value = false;
  consent.value = false;
  errorMessage.value = "";
};
</script>
