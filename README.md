# Client-Side Access Control Bypass — ecad.com.pk

**Type:** Broken Access Control (OWASP A01:2021)  
**Severity:** Medium  
**Status:** Disclosed to vendor [DATE] — Awaiting response  
**Researcher:** [your name/handle]

---

## Summary

The lesson unlock mechanism on ecad.com.pk relies entirely 
on client-side localStorage values with no server-side 
validation. Any authenticated user can unlock all course 
lessons by modifying browser storage directly.

---

## Vulnerability Details

**Root Cause:** Access control enforced in browser only  
**Location:** `localStorage.ecad_ct_training_submitted_r4_unlocked`  
**Impact:** Full course access bypass

### Technical Finding

Lesson unlock state is stored in localStorage:
```json
{"1": true, "2": true}
```

Setting all lesson IDs to `true` and reloading grants 
full access with zero server interaction.

---

## Proof of Concept

```javascript
// Unlock all lessons
let all = {};
for(let i = 1; i <= 8; i++) all[i] = true;
localStorage.setItem(
  'ecad_ct_training_submitted_r4_unlocked', 
  JSON.stringify(all)
);
localStorage.setItem('ecad_ct_training_submitted_r4_current', "8");
// Reload page — all lessons accessible
```

---

## Discovery Method

1. Opened browser DevTools → Network tab
2. Observed no server request on unlock attempt
3. Enumerated localStorage values
4. Identified unlock state key
5. Modified value directly → full access

**Tools used:** Chrome DevTools (no external tools required)

---

## Impact

- Any registered user can access all paid/locked content
- No authentication bypass required (must be logged in)
- No server logs generated — undetectable

---

## Recommended Fix

Move access control server-side:
- Validate lesson access on each page load via API
- Never trust client-supplied unlock state
- Store progress server-side tied to user account

---

## Timeline

| Date | Action |
|------|--------|
| [DATE] | Vulnerability discovered |
| [DATE] | Vendor notified via email |
| [DATE] | Public disclosure |

---

## References

- [OWASP A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [CWE-602: Client-Side Enforcement of Server-Side Security](https://cwe.mitre.org/data/definitions/602.html)
