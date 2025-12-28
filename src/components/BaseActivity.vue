<template>
    <BaseComment></BaseComment>
    <BaseComment></BaseComment>
    <BaseComment></BaseComment>
    <BaseComment></BaseComment>
</template>

<script>
    import BaseComment from '@/components/BaseComment.vue';

    export default {
        name: 'BaseActivity',
        components: {
            BaseComment
        },
        
    }
</script>
<style>
    .activity {
        display: flex;
        padding-top: 28px;
        padding-left: 28px;
        border-radius: 8px;
        max-width: 419px;
    }
</style>