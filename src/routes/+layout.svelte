<script lang="ts">
    import "./layout.css";
    import "#lib/app.css";
    import {
        Footer,
        Nav,
        NavButton,
        NavDropdown,
        NavLink,
    } from "@damillora/iuno";

    let { children, data }: LayoutProps = $props();
</script>

<Nav>
    {#snippet logoItem()}
        <!-- <img src={logo} class="h-8 mr-2" alt="phoebe-logo" /> -->

        <span class="text-lg text-blue-500">
            <span class="font-normal">Damillora</span>
        </span>
    {/snippet}

    {#snippet centerItems()}{/snippet}

    {#snippet rightItems()}
        <NavLink href="https://blog.nanao.moe">Blog</NavLink>
    {/snippet}
</Nav>

<svelte:head><title>Damillora</title></svelte:head>
<div class="pb-8">{@render children?.()}</div>
<Footer><p>Copyright (C) 2026 Damillora</p></Footer>
