## Don't import things using the absolute path


```typescript
❌ import { RIPPLE } from 'libs/anglify/src/composables/ripple/ripple.provider.ts';
```


```typescript
✅ import { RIPPLE } from '../../composables/ripple/ripple.provider';
``` 