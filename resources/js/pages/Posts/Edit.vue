<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, useForm } from '@inertiajs/vue3';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import InputError from '@/components/InputError.vue';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Post Edit',
        href: '/posts/edit',
    },
];

const props = defineProps<{
    post: Object & {
        id: number;
        title: string;
        body: string;
    };
}>();

const form = useForm({
    title: props.post.title || '',
    body: props.post.body || ''
});

const submit = () => {
    form.put(route('posts.update', { id: props.post.id }), {
        preserveScroll: true,
        onSuccess: () => form.reset()
    });
};
</script>

<template>
    <Head title="Post Create" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div class="flex h-full flex-1 flex-col gap-4 rounded-xl p-4">
            <div>
                <Link href="/posts" class="rounded bg-red-500 px-4 py-2 text-white hover:bg-red-600">Back</Link>
            </div>
            <form @submit.prevent="submit">
                <div class="grid gap-2">
                    <Label for="title">Title</Label>
                        <Input
                            id="title"
                            type="text"
                            class="mt-1 block w-full"
                            v-model="form.title"
                            required
                            autocomplete="username"
                            placeholder="Title"
                        />
                    <InputError class="mt-2" :message="form.errors.title" />
                </div>
                <div class="grid gap-2 mt-2">
                    <Label for="body">Body</Label>
                        <textarea
                            id="body"
                            type="text"
                            class="mt-1 block w-full flex h-14 w-full rounded-md border border-slate-300 bg-white px-3 py-2 text-sm placeholder-slate-400 shadow-sm focus:border-sky-500 focus:outline-none focus:ring-1 focus:ring-sky-500 disabled:cursor-not-allowed disabled:opacity-50"
                            v-model="form.body"
                            required
                            autocomplete="username"
                            placeholder="Body"
                        ></textarea>
                    <InputError class="mt-2" :message="form.errors.body" />
                </div>
                <div class="flex items-center gap-4 mt-3">
                    <Button>Submits</Button>
                </div>
            </form>
        </div>
    </AppLayout>
</template>
