# ADR-0001: Documentation License (CC BY 4.0)

## Status

Accepted

## Date

2026-01-30

## Context

The Open Construct Foundation needed to select an appropriate license for its governance documentation, including the Charter, Code of Conduct, Contributing guidelines, and other organizational documents.

Documentation licensing considerations include:

- **Accessibility:** Documentation should be freely available to the community
- **Attribution:** The foundation should receive credit for its work
- **Derivative works:** Others should be able to adapt and build upon the documentation
- **Simplicity:** The license should be widely understood and easy to comply with
- **Compatibility:** The license should not conflict with software licenses used in OCF projects

## Decision

The Open Construct Foundation adopts the **Creative Commons Attribution 4.0 International License (CC BY 4.0)** for all governance documentation.

## Rationale

### Why CC BY 4.0?

1. **Widely recognized:** CC BY 4.0 is one of the most commonly used open content licenses, understood by individuals and organizations worldwide.

2. **Permissive with attribution:** The license allows anyone to share, copy, redistribute, adapt, remix, transform, and build upon the material for any purpose, including commercially, as long as appropriate credit is given.

3. **No "ShareAlike" requirement:** Unlike CC BY-SA, this license does not require derivative works to use the same license, providing maximum flexibility for adopters.

4. **Clear separation from code:** Using a dedicated content license (CC BY 4.0) for documentation and a software license (Apache 2.0) for code creates clear boundaries and avoids confusion.

5. **Community standard:** Many open-source foundations and projects use CC BY 4.0 for documentation, making it a familiar choice for contributors.

### Alternatives Considered

| License | Reason Not Chosen |
|---------|------------------|
| CC0 (Public Domain) | No attribution requirement; foundation prefers credit |
| CC BY-SA 4.0 | ShareAlike requirement may be overly restrictive |
| MIT/Apache 2.0 | Software licenses; not designed for documentation |
| GNU FDL | Complex, includes "invariant sections" concept |

## Consequences

### Positive

- Clear, simple licensing for all documentation
- Easy for other organizations to adopt and adapt OCF documentation
- Foundation receives attribution for its governance work
- No licensing conflicts with Apache 2.0 software projects

### Negative

- Attribution requirement may be seen as burdensome by some (minimal impact)
- No copyleft protection means derivatives can be made proprietary

## Compliance

All governance documentation in this repository must include the following notice:

```
This work is licensed under the Creative Commons Attribution 4.0 International License.
https://creativecommons.org/licenses/by/4.0/
```

## References

- [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
- [CC License Chooser](https://chooser-beta.creativecommons.org/)
