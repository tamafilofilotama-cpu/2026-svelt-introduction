<script>
    let todos = $state([
        { title: "assignments 1", done: false},
        { title: "assignments 2", done: false}
        { title: "assignments 3", done: false}
    ]);
</script>

<h3> My todos</h3>
<ul>
    {#each todos as todo}
    <li> 
        <imput type = "checkbox" bind:checked={todo.done}
    </li>
        <li>(todo.title)
     </li>
        {/each}
</ul>