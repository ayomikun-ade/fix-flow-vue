<script setup lang="ts">
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import { toTypedSchema } from "@vee-validate/zod";
import { useForm } from "vee-validate";
import { signupSchema } from "@/lib/schema";
import { signup, isAuthenticated } from "@/lib/auth";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import {
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import {
  Card,
  CardContent,
  CardDescription,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";
import { toast } from "vue-sonner";
import { ArrowLeft } from "lucide-vue-next";
import Logo from "@/assets/workflow.png";
import Wavy from "@/assets/wave.svg";
import Circle from "@/assets/circle.svg";

const router = useRouter();
const isLoading = ref(false);

onMounted(() => {
  if (isAuthenticated()) {
    router.push("/dashboard");
  }
});

const formSchema = toTypedSchema(signupSchema);

const { handleSubmit } = useForm({
  validationSchema: formSchema,
  initialValues: {
    name: "",
    email: "",
    password: "",
  },
  validateOnMount: false,
});

const onSubmit = handleSubmit(async (values) => {
  isLoading.value = true;
  try {
    await signup({
      name: values.name,
      email: values.email,
      password: values.password,
    });
    toast.success("Account created successfully!");
    router.push("/dashboard");
  } catch (error) {
    toast.error(error instanceof Error ? error.message : "Signup failed");
  } finally {
    isLoading.value = false;
  }
});
</script>

<template>
  <div class="flex min-h-[80vh] items-center justify-center p-4">
    <figure className="absolute bottom-0 left-0 right-0 z-0">
      <img
        :src="Wavy"
        alt="Wavy background"
        className="h-36 w-auto md:h-full md:w-full object-cover"
        aria-hidden="true"
      />
    </figure>
    <figure className="absolute inset-0 -z-10">
      <img
        :src="Circle"
        alt="Wavy background"
        className="h-full w-full object-cover max-md:object-right"
        aria-hidden="true"
      />
    </figure>
    <div class="w-full max-w-md z-20">
      <router-link
        to="/"
        class="inline-flex items-center gap-2 text-sm text-muted-foreground hover:text-foreground mb-8 transition-colors"
      >
        <ArrowLeft class="h-4 w-4" />
        Back to home
      </router-link>

      <Card class="shadow-lg bg-white z-10">
        <div
          className="w-40 h-40 rounded-full bg-[#f2f2f2] absolute -z-10 right-0 top-1/7"
        />
        <CardHeader class="text-center">
          <div class="flex justify-center mb-4">
            <img
              :src="Logo"
              alt="FixFlow Logo"
              class="w-12 h-12"
              aria-hidden="true"
            />
          </div>
          <CardTitle class="text-2xl">Create Your Account</CardTitle>
          <CardDescription>Get started with FixFlow today</CardDescription>
        </CardHeader>
        <CardContent>
          <form @submit="onSubmit" class="space-y-4">
            <FormField
              v-slot="{ componentField }"
              name="name"
              :validate-on-blur="false"
              :validate-on-change="false"
              :validate-on-input="false"
              :validate-on-model-update="false"
            >
              <FormItem>
                <FormLabel>Full Name</FormLabel>
                <FormControl>
                  <Input placeholder="John Doe" v-bind="componentField" />
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <FormField
              v-slot="{ componentField }"
              name="email"
              :validate-on-blur="false"
              :validate-on-change="false"
              :validate-on-input="false"
              :validate-on-model-update="false"
            >
              <FormItem>
                <FormLabel>Email</FormLabel>
                <FormControl>
                  <Input
                    type="email"
                    placeholder="you@example.com"
                    v-bind="componentField"
                  />
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <FormField
              v-slot="{ componentField }"
              name="password"
              :validate-on-blur="false"
              :validate-on-change="false"
              :validate-on-input="false"
              :validate-on-model-update="false"
            >
              <FormItem>
                <FormLabel>Password</FormLabel>
                <FormControl>
                  <Input
                    type="password"
                    placeholder="••••••••"
                    v-bind="componentField"
                  />
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <Button type="submit" class="w-full" :disabled="isLoading">
              {{ isLoading ? "Creating account..." : "Create Account" }}
            </Button>
          </form>

          <div class="mt-6 text-center text-sm">
            <span class="text-muted-foreground">
              Already have an account?
            </span>
            <router-link
              to="/auth/login"
              class="text-primary hover:underline font-medium ml-1"
            >
              Sign in
            </router-link>
          </div>
        </CardContent>
      </Card>
    </div>
  </div>
</template>

<style scoped>
.gradient-hero {
  background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
}
</style>
