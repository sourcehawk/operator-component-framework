# When Apply is rejected: "field not declared in schema"

```text
failed to create typed patch object: .spec.nodeSets[0].volumeClaimTemplates[0].status:
field not declared in schema
```

The API server's field manager types a patch against the target's OpenAPI schema before merging, so a Go type that
describes more than the CRD declares fails the whole apply. The usual cause is a **core struct used as a field type**: a
CRD declaring `spec.nodeSets[].volumeClaimTemplates` as `[]corev1.PersistentVolumeClaim` marshals `status: {}` inside
every template while its own schema declares no `status` there. `Update` prunes the field silently, which is why the
error appears on the first apply after a move from `Update`-based reconciliation. The struct tag is not the missing
piece: `PersistentVolumeClaim.Status` does carry `json:"status,omitempty"`, and `omitempty` has no effect on a struct
value in `encoding/json`, so a zero status still marshals as `{}`.

**The framework has no hook for this.** No builder option rewrites the object between `Mutate` and the patch. Two
approaches work today.

**Sanitize in a `client.Client` decorator installed in `ReconcileContext.Client`.** The framework owns the apply path:
`applyResource` patches the very object `Mutate` stored as the resource's desired state, and the response is decoded
back into that same object, which the status, grace, and suspension handlers then read. A sanitizer must therefore prune
the request **and** put the server's response back into the typed object, which makes the decorator the only workable
place today.

```go
func (c applyClient) Patch(
    ctx context.Context, obj client.Object, patch client.Patch, opts ...client.PatchOption,
) error {
    if patch.Type() != types.ApplyPatchType {
        return c.Client.Patch(ctx, obj, patch, opts...)
    }
    content, err := runtime.DefaultUnstructuredConverter.ToUnstructured(obj)
    if err != nil {
        return err
    }
    u := &unstructured.Unstructured{Object: content}
    if u.GroupVersionKind().Empty() { // an unstructured object cannot infer its GVK from the Go type
        gvk, err := apiutil.GVKForObject(obj, c.Client.Scheme())
        if err != nil {
            return err
        }
        u.SetGroupVersionKind(gvk)
    }
    pruneUndeclaredFields(u) // delete the exact undeclared paths, here the nested status
    if err := c.Client.Patch(ctx, u, patch, opts...); err != nil {
        return err
    }
    return runtime.DefaultUnstructuredConverter.FromUnstructured(u.Object, obj) // response back into obj
}
```

Passing `patch` on unchanged is correct here. The framework always patches with `client.Apply`, which marshals the
object that it receives, so the request holds the pruned `u`. A `client.RawPatch` keeps its own bytes, so this decorator
does not prune one that your own code sends through the same client.

Keep `pruneUndeclaredFields` narrow, deleting named paths. A blanket "strip every empty map" pass eventually removes a
field the operator meant to send.

**Or manage the kind through the unstructured primitives** (`pkg/primitives/unstructured/*`), whose baseline is a
`*unstructured.Unstructured`. No Go struct is marshalled, so no undeclared field appears. The cost is the typed API:
mutations edit the content map through `editors.UnstructuredContentEditor`.
