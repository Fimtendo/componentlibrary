<template>
    <div class="btngroup">
        <button class="btngroup__button btngroup__button--first">home</button>
        <button class="btngroup__button btngroup__button--middle">stories</button>
        <button class="btngroup__button btngroup__button--middle">about</button>
        <button class="btngroup__button btngroup__button--last">info</button>
    </div>
</template>
<style lang="scss" scoped>
.btngroup {
    background-color: #3498db;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 16px;
    transition: background-color 0.3s ease;
    display: flex;
    justify-content: center;
    align-items: center;
    width: fit-content;
    margin: 0 auto;

    &__button {
        background-color: transparent;
        color: white;
        border: 2px solid white;
        padding: 8px 16px;
        margin: 0;
        cursor: pointer;
        font-size: 14px;
        transition: all 0.3s ease;

        &--first {
            border-top-left-radius: 4px;
            border-bottom-left-radius: 4px;
            border-right: none;
        }

        &--middle {
            border-right: none;
            border-left: none;
        }

        &--last {
            border-top-right-radius: 4px;
            border-bottom-right-radius: 4px;
            border-left: none;
        }

        &:hover {
            background-color: #2980b9;
            border: 2px solid black;
            padding: 8px 18px;
        }
    }
}
</style>