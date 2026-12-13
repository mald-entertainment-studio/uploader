<script>
    export let size = 16;
</script>

<span class="github-icon" style="--size: {size}px" aria-hidden="true"></span>

<style>
    .github-icon {
        display: inline-block;
        width: var(--size);
        height: var(--size);
        background-color: #fff;
        -webkit-mask: url("/static/github.svg") center / contain no-repeat;
        mask: url("/static/github.svg") center / contain no-repeat;
    }
</style>
