<script>
    import {onMount} from 'svelte';
    let todoItem = $state('');
    let todoList = $state([]);
    let todoCategory = $state('');
    let dueDate = $state('');
    //attempting time
    let dueTime = $state('');
    let storedList, convertedDate, convertedTime;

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

        // convert input date to readable format
        let dateRaw = new Date(dueDate);
        if (dateRaw instanceof Date && !isNaN(dateRaw)) {
            convertedDate = dateRaw.toLocaleDateString("en-US", {
                weekday: "long",
                year: "numeric",
                month: "long",
                day: "numeric"
            })
        } else {
            convertedDate = null;
        }

        // convert input time to 12-hour AM/PM format
        if (!dueTime) {
            convertedTime = null;
        } else {
            let [hours, minutes] = dueTime.split(':').map(Number);
            const period = hours >= 12 ? 'PM' : 'AM';
            console.log(hours % 12);
            hours = hours % 12 || 12; 
            convertedTime = `${hours}:${minutes.toString().padStart(2, '0')} ${period}`;
        }

        // adding todoItem to  todoList
        todoList = [...todoList, {
            text: todoItem,
            done: false,
            category: todoCategory,
            dueDate: convertedDate,
            dueTime: convertedTime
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

<!---------- Where the user puts properties in to get submitted -->
    <h2 class="instructions">Add item here:</h2>
    <div class="properties">
        <input type="text" name="todo-item" id="todo-item" bind:value={todoItem}>
    <script>…</script>

        <div class="dateTime">
            <label for="date">Date: </label>
            <input type="date" name="date" id="date" bind:value={dueDate}>
        </div>

        <div class="dateTime">
            <label for="time">Time: </label>
            <input type="time" name="time" id="time" bind:value={dueTime}>
        </div>
    </div>
    
<!---------- The highlighting (radio buttons and then the submit button) -->
    <h2 class="instructions">Choose highlight to categorize:</h2>
    <div class="radio">

        <div class="btnLabel">
            <input type="radio" name="category" id="important" value="important" bind:group={todoCategory}>
            <label for="important">Important</label>
        </div>

        <div class="btnLabel">
            <input type="radio" name="category" id="overdue" value="overdue" bind:group={todoCategory}>
            <label for="overdue">Overdue</label>
        </div>

        <div class="btnLabel">
            <input type="radio" name="category" id="notUrgent" value="notUrgent" bind:group={todoCategory}>
            <label for="notUrgent">Not Urgent</label>
        </div>

        <div class="btnLabel">
            <input type="radio" name="category" id="noHighlight" value="noHighlight" bind:group={todoCategory}>
            <label for="noHighlight">No Highlight</label>
        </div>
    </div>

    <div>
        <button class="addItem" type="submit">Add Item</button>
    </div>
</form>

<!---------- Actual to do list and all the things added to each submission -->
<div class="todo-list">

    <h3>Your to do list:</h3>
    <ul>
        {#each todoList as item, index}
            <li class="{item.category}">
                <input type="checkbox" bind:checked={item.done} onchange= {saveList}>
                <span class:done={item.done}>{item.text} 
                    {#if item.dueDate != null}<span>DUE: {item.dueDate}</span>{/if}
                    <span>Due Time: {item.dueTime}</span>
                </span>
                <button type="button" onclick={() => removeItem(index)}>REMOVE</button>
            </li>
        {/each}
    </ul>
</div>



<!-- CSS START ------------------------------------->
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
        color: rgb(88, 88, 88);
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
        align-items: center;
        max-width: 800px;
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
        h3 {
            padding-top: 3vw;
            padding-bottom: 1vw;
            margin-bottom: 0;
            font-size: 1.6rem;
        }
    }

    .radio {
        padding-top: 1vw;
        padding-bottom: 2vw;
        display: flex;
         
        .btnLabel {
            padding-right: 2vw;
        }
    }

    .instructions {
        margin-bottom: 0;
        font-size: 1.4rem;
    }

    input#important {
        accent-color: rgb(255, 217, 0);
        scale: 1.5;
    }

    input#overdue {
        accent-color: rgb(255, 83, 71);
        scale: 1.5;
    }

    input#notUrgent {
        accent-color: rgb(124, 202, 241);
        scale: 1.5;
    }

    input#noHighlight {
        accent-color: rgb(174, 174, 174);
        scale: 1.5;
    }

    input[type = checkbox] {
        accent-color: rgb(42, 137, 32);
        scale: 1.5;
    }

    .addItem {
        font-family: "Oswald", sans-serif;
        font-size: 1rem;
        border-radius: 10px;
        font-size: 1.1rem;
    }

    .properties {
        display: flex;
        flex-direction: column;
    }
    
    .dateTime {
        padding-top: .8vw;
    }

    /* Media Queries ------------------------------ */
@media screen and (max-width: 450px) {
    .createItem {
        padding-top: 1vw;
        padding-left: 3vw;
        padding-right: 3vw;
        padding-bottom: 3.5vw;
        border-radius: 20px;
        width: 90%;
    }
    .radio {
        padding-top: 4vw;
        padding-bottom: 4vw;
        display: flex;
        flex-direction: column;
         
        .btnLabel {
            padding-bottom: 2vw;
        }
    }

    .dateTime {
        padding-top: 3vw;
    }

    .important {
        margin-top: 5vw;
    }

    .overdue {
        margin-top: 5vw;
    }

    .notUrgent {
        margin-top: 5vw;
    }

    .noHighlight {
        margin-top: 5vw;
    }
}

</style>