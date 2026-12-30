# Mutator helpers for nested pod templates

A helper that edits the containers of a pod template nested in a CRD, such as one template per node group. It extends
the mutator that `ocf scaffold wrapper` generates, and lives in its own file beside `mutator.go`.

Record through the generated `Edit` method, never by adding a field to `featurePlan`. `featurePlan` lives in the
generated `mutator.go`, so a new field there is erased by the next `--force`. `Edit` appends to the active feature plan
and the generated `Apply` runs it, which keeps the helper entirely in your own file:

```go
// podtemplate.go, hand-written.
func (m *Mutator) EditNodeSetContainers(
    nodeSet string, sel selectors.ContainerSelector, fn func(*editors.ContainerEditor) error,
) {
    m.Edit(func(mq *examplev1.MessageQueue) error {
        for i := range mq.Spec.NodeSets {
            if mq.Spec.NodeSets[i].Name != nodeSet {
                continue
            }
            containers := mq.Spec.NodeSets[i].PodTemplate.Spec.Containers
            for j := range containers {
                if !sel(j, &containers[j]) {
                    continue
                }
                if err := fn(editors.NewContainerEditor(&containers[j])); err != nil {
                    return err
                }
            }
        }
        return nil
    })
}
```

**Matching is not identical to the built-in workloads.** A built-in takes one container snapshot per feature, after
presence operations and before any edit runs, and matches every selector in that feature against it, so a rename by one
edit cannot change what a later edit in the same feature selects. A helper recorded through `Edit` runs against the live
object, so a second call in the same feature sees the first call's renames. Reproducing the snapshot would mean editing
the generated `mutator.go`, which regeneration erases. Register name-specific helper calls before any call that renames
a container, or use `selectors.AllContainers()`. Within a single call it does not arise: each `ContainerEditor` is
scoped to the container it was given.
