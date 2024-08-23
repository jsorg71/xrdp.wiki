
```
HANDLE WTSOpenServerA(
  [in] LPSTR pServerName
);
```

```
void WTSCloseServer(
  [in] HANDLE hServer
);
```

```
void WTSFreeMemory(
  [in] PVOID pMemory
);
```

```
BOOL WTSWaitSystemEvent(
  [in]  HANDLE hServer,
  [in]  DWORD  EventMask,
  [out] DWORD  *pEventFlags
);
```

