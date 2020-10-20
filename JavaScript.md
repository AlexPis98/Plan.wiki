## Основные элементы взаимодействия с DOM

```js
document.querySelector('селектор');                   // Ищет элемент с классом (указывается в скобках)

console.log(document.querySelector('.page'));         // console.log- выводит информацию на консоль

элемент.classList.remove('класс')                     // убирает класс у элемента
элемент.classList.add('класс');                       // добавляет класс элементу

let variableName = 'Я значение переменной!';          // объявление переменной

элемент.classList.toggle('класс');                    // если у элемента есть класс, он его убирает, если класса нет, то он его добавляет

textContent                                           // хранит в себе текст, который содержит элемент
let paragraph = document.querySelector('p');
paragraph.textContent = 'бла блаб бла';               // Присваивает элементу (p) новый текст.

let someForm = document.querySelector('.some-form');  // 
someForm.onsubmit = function() {                      // onsubmit обработчик событий, отвечает за отправку формы
  console.log('Форма отправлена!');                    
};                                                    // 

let button = document.querySelector('button');        // 
button.onclick = function() {                         // onclick обработчик событий, означает «по клику»
  console.log('Клик!');                                  
};                                                    // 

let input = document.querySelector('input');          // 
console.log(input.value);                             // value - вытягивает данные из полей ввода.
```