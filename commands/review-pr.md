Please analyze and review the GitHub PR: $ARGUMENTS.

Please focus on the following for your code review:

1. **Logic errors** - incorrect algorithms, edge cases not handled, off-by-one errors
2. **Type/data issues** - mismatched types, incorrect assumptions about data structure  
3. **Missing assertions** - places where we should fail fast with clear error messages rather than proceeding with bad data
4. **Potential silent failures** - code that might produce incorrect results without obvious errors
5. **Data integrity** - operations that could corrupt or misinterpret scientific data
6. **Missed opportunities** - places where numpy/scipy/pandas functions could replace custom logic
7. **Unclear logic flow** - confusing variable or function names that don't clearly express intent

This is scientific code where correctness is paramount. We prefer to fail early and loudly rather than handle exceptions gracefully. Performance is secondary unless there are obvious easy wins.

If you need more context about existing functions or data structures, just ask and I can provide the relevant source files.
