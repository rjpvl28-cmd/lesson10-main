<template>
    <div
        class=""
    >
    </div>
</template>

<script>
    export default {
        name:'BaseComment',
        props: [
            "title",
        ],
        data() {
            return {

            }
        },
        computed: {
            commentClass() {
                return 
            }
        }
    };
</script>

<style>
    .comment {
        display: flex;
        gap: 28px;
        padding-top: 28px;
        padding-left: 28px;
    }
</style>