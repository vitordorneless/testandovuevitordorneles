<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, useForm } from '@inertiajs/vue3';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Posts',
        href: '/posts',
    },
];

const props = defineProps<{
    posts: Array<{
        id: number;
        title: string;
        body: string;
    }>;
}>();

const form = useForm({});

const deleteItem = (id: number) => {
    if (confirm('Are you sure you want to delete this post?')) {
        form.delete(route('posts.destroy', { id }), {
            preserveScroll: true,
        });
    }
};
</script>

<template>
    <Head title="Posts" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div class="flex h-full flex-1 flex-col gap-4 rounded-xl p-4">
            <div>
                <Link href="/posts/create" class="rounded bg-green-500 px-4 py-2 text-white hover:bg-green-600">Create New Post</Link>
            </div>
            <table class="w-full table-auto border-collapse border border-slate-200">                
                <thead>
                    <tr class="bg-slate-50">
                        <th class="border border-slate-300 px-4 py-2 text-left">ID</th>
                        <th class="border border-slate-300 px-4 py-2 text-left">Title</th>
                        <th class="border border-slate-300 px-4 py-2 text-left">Body</th>
                        <th class="border border-slate-300 px-4 py-2 text-left">Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="post in posts">
                        <td class="border border-slate-300 px-4 py-2">#{{ post.id }}</td>
                        <td class="border border-slate-300 px-4 py-2">{{ post.title }}</td>
                        <td class="border border-slate-300 px-4 py-2">{{ post.body }}.</td>
                        <td class="border border-slate-300 px-4 py-2">
                            <Link :href="`posts/${post.id}/edit`" class="rounded bg-blue-500 px-3 py-1 text-white hover:bg-blue-600">Edit</Link>
                            <button @click="deleteItem(post.id)" class="rounded bg-red-500 px-3 py-1 text-white hover:bg-red-600">Delete</button>
                        </td>
                    </tr>
                </tbody>
            </table>


        </div>
    </AppLayout>
</template>
