<script setup lang="ts">
import { Button } from '@/components/ui/button';
import { Form, FormControl, FormField, FormItem, FormLabel, FormMessage } from '@/components/ui/form';
import { Input } from '@/components/ui/input';
import { Stepper, StepperDescription, StepperItem, StepperSeparator, StepperTitle, StepperTrigger } from '@/components/ui/stepper';
import { toTypedSchema } from '@vee-validate/zod';
import { Check, Circle, Dot } from 'lucide-vue-next';
import { ref } from 'vue';
import * as z from 'zod';
import { toast } from 'vue-sonner'
import AuthBase from '@/layouts/AuthLayout.vue';
import { Head, router } from '@inertiajs/vue3';
import TextLink from '@/components/TextLink.vue';
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from "@/components/ui/alert-dialog"

const props = defineProps<{
    email_exists?: boolean;
}>();

const formSchema = [
    z.object({
        first_name: z.string().min(1, { message: 'Required'}).max(255),
        middle_name: z.string().max(255).optional(),
        last_name: z.string().min(1, { message: 'Required'}).max(255),
        email: z.string().email().max(255),
        mobile_number: z
            .string()
            .regex(/^\+\d+$/, { message: 'Mobile number must start with + and contain only digits.' })
            .min(10, { message: 'Mobile number must be at least 10 digits' })
            .max(15, { message: 'Mobile number must be at most 15 digits' })

    }),
    z.object({
        username: z.string().max(255),
        password: z
            .string()
            .min(8)
            .max(50)
            .regex(/\d/, { message: 'Password must contain at least one number' }),
        password_confirmation: z.string(),
    })
    .refine(
        (values) => {
            return values.password === values.password_confirmation;
        },
        {
            message: 'Passwords must match!',
            path: ['password_confirmation'],
        },
    ),
    z.object({
        favoriteDrink: z.union([z.literal('coffee'), z.literal('tea'), z.literal('soda')]),
    }),
];

const stepIndex = ref(1);
const steps = [
    {
        step: 1,
        title: 'Step 1',
        description: 'Personal Information',
    },
    {
        step: 2,
        title: 'Step 2',
        description: 'Create Username & Password',
    },
];

const onSubmit = (values: any, resetForm) => {
    router.post(route('register'), values, {
        onError: (errors) => {
            console.log(errors)
            toast.error('Registration failed', {
                description: Object.values(errors).join(', '),
                // descriptionClass: '!text-white',
                class: '!text-white !bg-red-600',
                classes: {
                    description: '!text-white',
                },
            });
        },
        onSuccess: () => {
            resetForm();
            showDialog.value = true;
        }
    });
};

const showDialog = ref<boolean>(false)

const goToLogin = () => {
    window.location.href = route('login')
}

const checkEmail = (email: string, setErrors) => {
    router.get(route('check-email'), { email }, {
        preserveState: true,
        preserveUrl: true,
        onSuccess: () => {
            if (props.email_exists) {
                setErrors('Email is already taken.');
            } else {
                setErrors(null);
            }
        },
        onError: (error) => {
            //
        }
    });
};
</script>

<template>
    <AuthBase title="Create an account" description="Enter your details below to create your account">
        <Head title="Register" />

        <Form v-slot="{ meta, values, validate, resetForm }" as="" keep-values :validation-schema="toTypedSchema(formSchema[stepIndex - 1])">
            <Stepper v-slot="{ isNextDisabled, isPrevDisabled, nextStep, prevStep }" v-model="stepIndex" class="block w-full">
                <form
                    @submit="
                        (e) => {
                            e.preventDefault();
                            validate();

                            if (stepIndex === steps.length && meta.valid) {
                                onSubmit(values, resetForm);
                            }
                        }
                    "
                >
                    <div class="flex-start flex w-full gap-2">
                        <StepperItem
                            v-for="step in steps"
                            :key="step.step"
                            v-slot="{ state }"
                            class="relative flex w-full flex-col items-center justify-center"
                            :step="step.step"
                        >
                            <StepperSeparator
                                v-if="step.step !== steps[steps.length - 1].step"
                                class="absolute top-5 right-[calc(-50%+10px)] left-[calc(50%+20px)] block h-0.5 shrink-0 rounded-full bg-muted group-data-[state=completed]:bg-primary"
                            />

                            <StepperTrigger as-child>
                                <Button
                                    :variant="state === 'completed' || state === 'active' ? 'default' : 'outline'"
                                    size="icon"
                                    class="z-10 shrink-0 rounded-full"
                                    :class="[state === 'active' && 'ring-2 ring-ring ring-offset-2 ring-offset-background']"
                                    :disabled="state !== 'completed' && !meta.valid"
                                >
                                    <Check v-if="state === 'completed'" class="size-5" />
                                    <Circle v-if="state === 'active'" />
                                    <Dot v-if="state === 'inactive'" />
                                </Button>
                            </StepperTrigger>

                            <div class="mt-5 flex flex-col items-center text-center">
                                <StepperTitle :class="[state === 'active' && 'text-primary']" class="text-sm font-semibold transition lg:text-base">
                                    {{ step.title }}
                                </StepperTitle>
                                <StepperDescription
                                    :class="[state === 'active' && 'text-primary']"
                                    class="sr-only text-xs text-muted-foreground transition md:not-sr-only lg:text-sm"
                                >
                                    {{ step.description }}
                                </StepperDescription>
                            </div>
                        </StepperItem>
                    </div>

                    <div class="mt-4 flex flex-col gap-4">
                        <template v-if="stepIndex === 1">
                            <FormField v-slot="{ componentField }" name="first_name">
                                <FormItem>
                                    <FormLabel>First Name</FormLabel>
                                    <FormControl>
                                        <Input type="text" v-bind="componentField" placeholder="Enter your first name"/>
                                    </FormControl>
                                    <FormMessage />
                                </FormItem>
                            </FormField>
                            <FormField v-slot="{ componentField }" name="middle_name">
                                <FormItem>
                                    <FormLabel>Middle Name</FormLabel>
                                    <FormControl>
                                        <Input type="text" v-bind="componentField" placeholder="Enter your middle name"/>
                                    </FormControl>
                                    <FormMessage />
                                </FormItem>
                            </FormField>
                            <FormField v-slot="{ componentField }" name="last_name">
                                <FormItem>
                                    <FormLabel>Last Name</FormLabel>
                                    <FormControl>
                                        <Input type="text" v-bind="componentField" placeholder="Enter your surname"/>
                                    </FormControl>
                                    <FormMessage />
                                </FormItem>
                            </FormField>

                            <FormField v-slot="{ componentField, setErrors }" name="email">
                                <FormItem>
                                    <FormLabel>Email</FormLabel>
                                    <FormControl>
                                        <Input
                                            type="email"
                                            v-bind="componentField"
                                            placeholder="Enter your email"
                                            @blur="(e) => {
                                            componentField.onBlur(e)
                                            checkEmail(e.target.value, setErrors)
                                            }"
                                        />
                                    </FormControl>
                                    <FormMessage />
                                </FormItem>
                            </FormField>

                            <FormField v-slot="{ componentField }" name="mobile_number">
                                <FormItem>
                                    <FormLabel>Mobile Number</FormLabel>
                                    <FormControl>
                                        <Input type="tel" v-bind="componentField" placeholder="+639123456789" />
                                    </FormControl>
                                    <FormMessage />
                                </FormItem>
                            </FormField>
                        </template>

                        <template v-if="stepIndex === 2">
                            <FormField v-slot="{ componentField }" name="username">
                                <FormItem>
                                    <FormLabel>Username</FormLabel>
                                    <FormControl>
                                        <Input type="text" v-bind="componentField" />
                                    </FormControl>
                                    <FormMessage />
                                </FormItem>
                            </FormField>
                            <FormField v-slot="{ componentField }" name="password">
                                <FormItem>
                                    <FormLabel>Password</FormLabel>
                                    <FormControl>
                                        <Input type="password" v-bind="componentField" />
                                    </FormControl>
                                    <FormMessage />
                                </FormItem>
                            </FormField>

                            <FormField v-slot="{ componentField }" name="password_confirmation">
                                <FormItem>
                                    <FormLabel>Confirm Password</FormLabel>
                                    <FormControl>
                                        <Input type="password" v-bind="componentField" />
                                    </FormControl>
                                    <FormMessage />
                                </FormItem>
                            </FormField>
                        </template>
                    </div>

                    <div class="mt-4 flex items-center justify-between">
                        <Button :disabled="isPrevDisabled" variant="outline" size="sm" @click="prevStep()"> Back </Button>
                        <div class="flex items-center gap-3">
                            <Button
                                v-if="stepIndex !== 2"
                                type="submit"
                                size="sm"
                                @click="meta.valid && nextStep()"
                            >
                                Next
                            </Button>
                            <Button v-if="stepIndex === 2" size="sm" type="submit"> Submit </Button>
                        </div>
                    </div>
                </form>
            </Stepper>
        </Form>
        <div class="text-center text-sm text-muted-foreground">
            Already have an account?
            <TextLink :href="route('login')" class="underline underline-offset-4" :tabindex="6">Log in</TextLink>
        </div>
        <AlertDialog v-model:open="showDialog">
            <AlertDialogContent>
            <AlertDialogHeader>
                <AlertDialogTitle>Successfully signed up 🎉</AlertDialogTitle>
                <AlertDialogDescription>
                Your account has been created. Redirecting you to login...
                </AlertDialogDescription>
            </AlertDialogHeader>

            <AlertDialogFooter>
                <AlertDialogAction @click="goToLogin()">
                Go to Login
                </AlertDialogAction>
            </AlertDialogFooter>
            </AlertDialogContent>
        </AlertDialog>
    </AuthBase>
</template>
