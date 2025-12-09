<template>
    <div class="inputfield">
        <label class="inputfield__label">Text Input</label>
        <input type="text" class="inputfield__input" placeholder="Enter text here..." />
    </div>
</template>
<style lang="scss" scoped>
.inputfield {
    background-color: #1b1e1f;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 16px;
    transition: background-color 0.3s ease;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: fit-content;
    margin: 0 auto;
    gap: 8px;

    &__label {
        background-color: transparent;
        color: white;
        padding: 8px 16px;
        margin-left: 5px;
        cursor: pointer;
        font-size: 14px;
        transition: all 0.3s ease;
        float:left;
    }
    &__input {
        height:auto;
        width:20rem;
        color:white;
        border: 1px solid rgb(255, 255, 255);
        border-radius: 5px;
        &:hover {
            transition: background-color 0.3s ease;
            background-color: #7e7878a1;
        }
        &:focus {
            outline:none;
            border: 1px solid #3498db;
        }
    }
}
</style>