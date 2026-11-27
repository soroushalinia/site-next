<script setup lang="ts">
import { fetchLocalizedContent } from "../composables/useFetchLocalized";
import { useLocaleInfo } from "../composables/useLocaleInfo";

const { t } = useI18n();
const { buildPageTitle } = useSiteSeo();
const { locale, prefix, isFa } = useLocaleInfo();

useScrollReveal();

const { data: page } = await useAsyncData(
  "about-" + prefix.value,
  () => fetchLocalizedContent("content", { first: true, locale: locale.value }),
  { watch: [prefix] },
);

const about = computed(() => page.value?.meta?.about);

const experience = computed(
  () =>
    (about.value?.experience ?? []) as {
      period: string;
      title: string;
      company: string;
      url?: string;
      summary?: string;
      description: string[];
    }[],
);

const skillLogos: Record<string, string> = {
  Zabbix: "zabbix.svg",
  HAProxy: "haproxy.svg",
  VMware: "vmware.svg",
  k0s: "k0s.png",
  containerd: "containerd.svg",
  Calico: "calico.png",
  Loki: "loki.svg",
  Alertmanager: "alertmanager.svg",
};

const skillIcons: Record<string, string> = {
  Python: "i-simple-icons-python",
  Golang: "i-simple-icons-go",
  Go: "i-simple-icons-go",
  JavaScript: "i-simple-icons-javascript",
  Bash: "i-lucide-terminal",
  TypeScript: "i-simple-icons-typescript",
  Linux: "i-simple-icons-linux",
  "Linux Administration": "i-simple-icons-linux",
  "مدیریت لینوکس": "i-simple-icons-linux",
  Systemd: "i-lucide-terminal",
  "Bash Scripting": "i-lucide-terminal",
  "اسکریپت‌نویسی Bash": "i-lucide-terminal",
  "Network Troubleshooting": "i-lucide-network",
  "رفع اشکال شبکه": "i-lucide-network",
  Docker: "i-simple-icons-docker",
  Kubernetes: "i-simple-icons-kubernetes",
  Helm: "i-simple-icons-helm",
  RBAC: "i-lucide-shield",
  Ingress: "i-lucide-route",
  "MinIO (S3)": "i-simple-icons-minio",
  Ceph: "i-simple-icons-ceph",
  SeaweedFS: "i-lucide-database",
  Terraform: "i-simple-icons-terraform",
  Ansible: "i-simple-icons-ansible",
  Nginx: "i-simple-icons-nginx",
  "Reverse Proxies": "i-lucide-forward",
  "ریورس‌پروکسی": "i-lucide-forward",
  DNS: "i-lucide-globe",
  "TCP/IP": "i-lucide-network",
  "SSL/TLS": "i-lucide-lock",
  Traefik: "i-simple-icons-traefikproxy",
  "GitLab CI/CD": "i-simple-icons-gitlab",
  "GitHub Actions": "i-simple-icons-githubactions",
  Gitea: "i-simple-icons-gitea",
  "Woodpecker CI": "i-lucide-rocket",
  Git: "i-simple-icons-git",
  ArgoCD: "i-simple-icons-argo",
  Prometheus: "i-simple-icons-prometheus",
  Grafana: "i-simple-icons-grafana",
  "ELK Stack": "i-simple-icons-elasticsearch",
  RabbitMQ: "i-simple-icons-rabbitmq",
  Kafka: "i-simple-icons-apachekafka",
  NATS: "i-simple-icons-natsdotio",
  Nexus: "i-simple-icons-sonatype",
  PostgreSQL: "i-simple-icons-postgresql",
  MySQL: "i-simple-icons-mysql",
  MongoDB: "i-simple-icons-mongodb",
  Redis: "i-simple-icons-redis",
  FastAPI: "i-simple-icons-fastapi",
  Django: "i-simple-icons-django",
  Gin: "i-simple-icons-gin",
  "Gorilla Mux": "i-lucide-route",
  Nuxt: "i-simple-icons-nuxtdotjs",
  Vue: "i-simple-icons-vuedotjs",
  Svelte: "i-simple-icons-svelte",
  "Next.js": "i-simple-icons-nextdotjs",
  React: "i-simple-icons-react",
};

const skills = computed(
  () =>
    (about.value?.skills ?? []) as {
      category: string;
      items: string[];
      icon: string;
    }[],
);

const certificates = computed(
  () =>
    (about.value?.certificates ?? []) as {
      title: string;
      org: string;
      date: string;
      url?: string;
    }[],
);

useSeoMeta({
  title: t("about_page.title"),
  description: t("about_page.description"),
  ogTitle: () => buildPageTitle(t("about_page.title")),
  ogType: "profile",
  twitterTitle: () => buildPageTitle(t("about_page.title")),
});
</script>

<template>
  <div class="flex flex-col gap-16 py-12">
    <svg width="0" height="0" class="absolute" aria-hidden="true">
      <defs>
        <filter id="skill-blue-light" color-interpolation-filters="sRGB">
          <feColorMatrix type="saturate" values="0" />
          <feComponentTransfer>
            <feFuncR type="table" tableValues="0.161 0.94" />
            <feFuncG type="table" tableValues="0.322 0.97" />
            <feFuncB type="table" tableValues="0.851 1" />
          </feComponentTransfer>
        </filter>
        <filter id="skill-blue-dark" color-interpolation-filters="sRGB">
          <feColorMatrix type="saturate" values="0" />
          <feComponentTransfer>
            <feFuncR type="table" tableValues="0.376 0.027" />
            <feFuncG type="table" tableValues="0.647 0.067" />
            <feFuncB type="table" tableValues="0.980 0.122" />
          </feComponentTransfer>
        </filter>
      </defs>
    </svg>
    <div class="text-center reveal">
      <h1 class="text-3xl sm:text-4xl font-bold">
        {{ t("about_page.title") }}
      </h1>
    </div>

    <p class="text-muted-foreground leading-relaxed text-center reveal">
      {{ t("about_page.bio") }}
    </p>

    <section>
      <h2 class="text-2xl font-semibold mb-8 text-center reveal">
        {{ t("about_page.experience_title") }}
      </h2>

      <div class="relative" :dir="isFa ? 'rtl' : 'ltr'">
        <div
          class="absolute top-0 bottom-0 w-px bg-border"
          :class="isFa ? 'right-3' : 'left-3'"
        />

        <div class="flex flex-col gap-8">
          <div
            v-for="(item, i) in experience"
            :key="i"
            class="flex gap-6 reveal"
            :style="{ animationDelay: `${i * 100}ms` }"
          >
            <div class="flex flex-col items-center">
              <div
                class="size-6 rounded-full bg-primary flex items-center justify-center z-10"
              >
                <div class="size-2 rounded-full bg-primary-foreground" />
              </div>
            </div>

            <div
              class="flex-1 rounded-lg border bg-card p-5"
              :dir="isFa ? 'rtl' : 'ltr'"
            >
              <div class="flex flex-wrap items-baseline gap-x-2 gap-y-1 mb-2">
                <span class="text-xs text-muted-foreground tabular-nums">
                  {{ item.period }}
                </span>
                <span class="font-semibold">{{ item.title }}</span>
                <span class="text-muted-foreground">@</span>
                <a
                  v-if="item.url"
                  :href="item.url"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-muted-foreground hover:text-primary underline-offset-4 hover:underline transition-colors"
                >
                  {{ item.company }}
                </a>
                <span v-else class="text-muted-foreground">{{
                  item.company
                }}</span>
              </div>
              <p v-if="item.summary" class="mt-2 text-sm leading-relaxed">
                {{ item.summary }}
              </p>
              <ul
                class="mt-2 flex flex-col gap-1.5 list-disc ps-5 text-sm text-muted-foreground leading-relaxed"
                :dir="isFa ? 'rtl' : 'ltr'"
              >
                <li v-for="(point, j) in item.description" :key="j">
                  {{ point }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section>
      <h2 class="text-2xl font-semibold mb-8 text-center reveal">
        {{ t("about_page.skills_title") }}
      </h2>

      <div class="flex flex-col gap-4">
        <div
          v-for="(group, i) in skills"
          :key="group.category"
          class="rounded-lg border bg-card p-5 reveal"
          :style="{ animationDelay: `${i * 100}ms` }"
        >
          <div class="flex items-center gap-2 mb-3">
            <UIcon :name="group.icon" class="size-5 text-primary" />
            <h3 class="font-semibold">{{ group.category }}</h3>
          </div>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="skill in group.items"
              :key="skill"
              class="inline-flex items-center gap-1 px-2.5 py-1 rounded-sm text-xs font-medium bg-primary/10 text-primary"
            >
              <img
                v-if="skillLogos[skill]"
                :src="`/images/technologies/${skillLogos[skill]}`"
                alt=""
                class="skill-logo size-3.5 shrink-0 object-contain"
              />
              <UIcon
                v-else
                :name="skillIcons[skill] || 'i-lucide-circle'"
                class="size-3.5"
              />
              {{ skill }}
            </span>
          </div>
        </div>
      </div>
    </section>

    <section v-if="certificates.length">
      <h2 class="text-2xl font-semibold mb-8 text-center reveal">
        {{ t("about_page.certificates_title") }}
      </h2>

      <div class="flex flex-col gap-4">
        <component
          :is="cert.url ? 'a' : 'div'"
          v-for="(cert, i) in certificates"
          :key="i"
          :href="cert.url"
          :target="cert.url ? '_blank' : undefined"
          :rel="cert.url ? 'noopener noreferrer' : undefined"
          class="flex items-center gap-4 rounded-lg border bg-card p-5 reveal transition-colors"
          :class="cert.url ? 'hover:border-primary/50' : ''"
          :style="{ animationDelay: `${i * 100}ms` }"
        >
          <div
            class="size-10 rounded-md bg-primary/10 flex items-center justify-center shrink-0"
          >
            <UIcon name="i-lucide-award" class="size-5 text-primary" />
          </div>
          <div class="flex-1 min-w-0">
            <div class="font-semibold">{{ cert.title }}</div>
            <div class="text-sm text-muted-foreground">
              {{ cert.org }} · {{ cert.date }}
            </div>
          </div>
          <UIcon
            v-if="cert.url"
            name="i-lucide-external-link"
            class="size-4 text-muted-foreground shrink-0"
          />
        </component>
      </div>
    </section>
  </div>
</template>

<style scoped>
.skill-logo {
  filter: url("#skill-blue-light");
}

:global(.dark) .skill-logo {
  filter: url("#skill-blue-dark");
}
</style>
