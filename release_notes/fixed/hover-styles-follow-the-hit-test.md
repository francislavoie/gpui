gpui: Lay out `hover` and `group_hover` styles from the same hover state that
paint uses. When an element moved under a still pointer, as in a list that
scrolled, its laid-out hover style (a size, or the text color its children
inherit) kept the old state until the next mouse move, while its painted
background had already changed.
