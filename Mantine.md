Mantine components use these features:

* styles are generated from `createStyles()`
  * `const useStyles = createStyles()`
* styles TS from type `XStylesNames = Selectors<typeof useStyles>`

* props extend `DefaultProps<StylesNames>`
  * depends on styles

* default props use `useMantineDefaultProps()`

* forwardRef to access inside ref

* polymorphic component if you want to use a different component as root (or something)
  * use `SharedXProps` and `PolymorphicComponentProps<>`
  * `PolymorphicRef<>`

* variants
  * depends on styles (i think)
  * each variant gets it's own style
