<script lang="ts">
  import { page } from "$app/stores";
    import Icon from "@iconify/svelte";
    import Page from "../../../routes/+page.svelte";

  export let href: string = "";
  export let title: string | undefined = undefined;
</script>

<a
    class="text-blue-700 leading-7 break-all dark:text-blue-300 hover:underline inline"
    target="{href.startsWith("/") ? "_self" : "_blank"}"
    {href}
    {title}><slot /></a
  >