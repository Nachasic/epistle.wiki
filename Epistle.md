Here be technical docs for the project

## Entities

### Line
#### Line atom

```typescript
export interface ILineAtom {
    type: 'WORD' | 'PAUSE',
    value: string,
    id?: string,
    pace?: 'X-SLOW' | 'SLOW' | 'NORMAL' | 'FAST' | 'X-FAST',
    articulation?: 'WORD' | 'PAIR' | 'LETTER',
    effect?: 'NONE' | 'BOUNCE' | 'STOMP'
}
```
#### Line

```typescript
export interface IEpistleLine {
    lineId: string,
    role?: 'NPC' | 'PLAYER',
    line: ILineAtom[]
}
```

### Line sequence
#### Line list
#### Outcomes

