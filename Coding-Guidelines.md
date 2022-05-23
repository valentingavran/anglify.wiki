## Import nothing using the absolute path

❌
```typescript
import { RIPPLE } from 'libs/anglify/src/composables/ripple/ripple.provider.ts';
```
✅
```typescript
import { RIPPLE } from '../../composables/ripple/ripple.provider';
``` 

## Export all typescript files of the module in the index.ts (except test files)
❌
```typescript
export * from './modules/chip/chip-settings.token';
export * from './modules/chip/chip.interface';
export * from './modules/chip/chip.component';
// module not exported
```
✅
```typescript

export * from './modules/chip/chip-settings.token';
export * from './modules/chip/chip.interface';
export * from './modules/chip/chip.component';
export * from './modules/chip/chip.module';
```

## Key CSS definitions must be configurable via Custom CSS Properties
## All texts must use the global typography
## _variables.scss must not contain any comments 