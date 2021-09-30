The simplest implementation for DrawLang is just an svg template language.

This could look something like

```html
node Vertex(x,y)
  <circle r="50" cx="{{x}}", cy="{{y}}">
end
```