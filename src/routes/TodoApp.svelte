<script>
    import {onMount} from 'svelte';
    let todoItem = $state('');
    let todoList = $state([]);
    let todoCategory = $state('');
    let dueDate = $state('');
    let storedList;

    onMount(() => {
        storedList = localStorage.getItem('storedList');
        if (storedList) {
            todoList = JSON.parse(storedList);  
        }
    })


    function saveList() {
        return storedList = localStorage.setItem('storedList', JSON.stringify(todoList));
    }

    function addItem(event) {
        // prevent form submission from destroying page
        event.preventDefault();
        let dateRaw = new Date(dueDate)
        let convertedDate = dateRaw.toLocaleDateString("en-US", {
            weekday: "long",
            year: "numeric",
            month: "long",
            day: "numeric"
        })

            // adding todoItem to  todoList
        todoList = [...todoList, {
            text: todoItem,
            done: false,
            category: todoCategory,
            dueDate: convertedDate
        }];

        // clear todoItem
        todoItem = '';
        saveList();

    }

    function removeItem(index) {
        todoList.splice(index,1);
        saveList();
    }



    $inspect(todoList);
</script>


<form onsubmit={addItem} class="createItem">

    <p class="instructions">Add item here:</p>
    <input type="text" name="todo-item" id="todo-item" bind:value={todoItem}>

    <input type="date" name="date" id="date" bind:value={dueDate}>
    
    <p class="instructions">Choose highlight to categorize:</p>
    <div class="radio">
        <input type="radio" name="category" id="important" value="important" bind:group={todoCategory}>
        <label for="important">Important</label>

        <input type="radio" name="category" id="overdue" value="overdue" bind:group={todoCategory}>
        <label for="overdue">Overdue</label>

        <input type="radio" name="category" id="notUrgent" value="notUrgent" bind:group={todoCategory}>
        <label for="notUrgent">Not Urgent</label>

        <input type="radio" name="category" id="noHighlight" value="noHighlight" bind:group={todoCategory}>
        <label for="noHighlight">No Highlight</label>
    </div>

    <div>
        <button class="addItem" type="submit">Add Item</button>
    </div>
</form>

<div class="todo-list">

    <h2>Your to do list:</h2>
    <ul>
        {#each todoList as item, index}
            <li class="{item.category}">
                <input type="checkbox" bind:checked={item.done} onchange= {saveList}>
                <span class:done={item.done}>{item.text} <span>DUE: {item.dueDate}</span></span>
                <button type="button" onclick={() => removeItem(index)}>REMOVE</button>
            </li>
        {/each}
    </ul>
</div>


<style>

    .createItem {
        background-color: pink;
        padding-top: .5vw;
        padding-left: 2vw;
        padding-right: 2vw;
        padding-bottom: 2.5vw;
        border-radius: 30px;
        width: fit-content;
    }

    .done {
        color: rgb(91, 90, 90);
        text-decoration: line-through;
    }

    ul {
        list-style: none;
        margin: 0;
        padding: 0;
        padding-top: 1vw;

    }

    li {
        padding-top: .6vw;
        padding-bottom: .6vw;
        border-radius: 15px;
        margin-bottom: .6vw;
        display: flex;
        gap: 1em;
    }
    li span span {
        display: block;
        font-family: 'Oswald', sans-serif;
        font-size: 1rem;
        font-weight: normal;
    }
    .important {
        background-color: rgb(255, 217, 0);
        padding-left: 1vw;
        width: fit-content;
    }

    .overdue {
        background-color: rgb(255, 83, 71);
        padding-left: 1vw;
        width: fit-content;
    }

    .notUrgent {
        background-color: rgb(124, 202, 241);
        padding-left: 1vw;
        width: fit-content;
    }

    .noHighlight {
        padding-left: 1vw;
        width: fit-content;
    }

    .todo-list {
        button{
            border-radius: 10px;
            margin-left: 1.3vw;
            margin-right: 1.3vw;
            font-family: "Oswald", sans-serif;
            font-size: 1rem;
        }
        h2 {
            padding-top: 3vw;
            padding-bottom: 1vw;
            margin-bottom: 0;
            font-size: 1.6rem;
        }
    }

    .radio {
        padding-top: 1vw;
        padding-bottom: 3vw;
            
    }

    .instructions {
        margin-bottom: 0;
        font-size: 1.4rem;
    }

    input#important {
        accent-color: rgb(255, 217, 0);
    }

    input#overdue {
        accent-color: rgb(255, 83, 71);
    }

    input#notUrgent {
        accent-color: rgb(124, 202, 241);
    }

    .addItem {
        font-family: "Oswald", sans-serif;
        font-size: 1rem;
        border-radius: 10px;
        font-size: 1.1rem;
    }

</style>