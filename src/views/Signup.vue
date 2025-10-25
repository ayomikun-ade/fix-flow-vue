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
  <div class="flex min-h-[80vh] items-center justify-center bg-muted/30 p-4">
    <div class="w-full max-w-md z-20">
      <router-link
        to="/"
        class="inline-flex items-center gap-2 text-sm text-muted-foreground hover:text-foreground mb-8 transition-colors"
      >
        <ArrowLeft class="h-4 w-4" />
        Back to home
      </router-link>

      <Card class="shadow-lg">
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
            <FormField v-slot="{ componentField }" name="name">
              <FormItem>
                <FormLabel>Full Name</FormLabel>
                <FormControl>
                  <Input placeholder="John Doe" v-bind="componentField" />
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <FormField v-slot="{ componentField }" name="email">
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

            <FormField v-slot="{ componentField }" name="password">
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
