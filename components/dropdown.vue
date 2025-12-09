<template>
    <div class="dropdown">
        <button class="dropdown__button">Dropdown Menu</button>
            <div class="dropdown__content">
                <a href="#">Link 1</a>
                <a href="#">Link 2</a>
                <a href="#">Link 3</a>
            </div>
    </div>

</template>
<style lang="scss" scoped>
.dropdown {
    color: white;
    border: none;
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

    &:hover {
        background-color: #4d4d4d;
    }

    &:hover .dropdown__content {
        display: block;
    }

    &__button {
        background-color: transparent;
        color: white;
        padding: 8px 16px;
        min-width: 160px;
        margin: 0;
        cursor: pointer;
        font-size: 14px;
        transition: all 0.3s ease;
    }

    &__content {
        display: none;
        flex-direction: column;
        background-color: #2a2a2a;
        position: relative;
        min-width: 160px;
        box-shadow: 0px 8px 16px 0px rgba(0,0,0,0.2);
        z-index: 2;

        a {
            color: white;
            padding: 12px 16px;
            text-decoration: none;
            display: block;

            &:hover {
                background-color: #4d4d4d;
            }
        }
    }
}
</style>