# GO-002 — Types, structs, slices and maps

> **In one sentence:** Go makes you **declare the shape of your data** (structs with typed fields), and that's exactly how Kubernetes objects look in Go (`Pod{Metadata, Spec, Status}`), so learning structs, slices and maps is learning to read the Kubernetes API types.

**Level:** L0. **Builds on:** [GO-001](GO-001-why-go-toolchain-modules.md). **Next:** GO-003 — errors, packages, interfaces.

---

## 1. Basic types and variables

```go
var name string = "node-01"
replicas := 3                 // := declares and infers the type (inside functions)
cpu := 0.5                    // float64
ready := true                 // bool
const maxRestarts = 5
var unset int                 // every type has a zero value: 0, "", false, nil
```

Go has no implicit conversions: `float64(replicas) * cpu`.

## 2. Structs: named shapes

```go
type Node struct {
	Name     string            `json:"name"`
	Ready    bool              `json:"ready"`
	Labels   map[string]string `json:"labels,omitempty"`
	GPUCount int               `json:"gpuCount"`
}

n := Node{Name: "node-01", Ready: true, GPUCount: 8}
n.Labels = map[string]string{"node-role.kubernetes.io/worker": ""}
fmt.Printf("%+v\n", n)        // {Name:node-01 Ready:true Labels:map[...] GPUCount:8}
```

The `json:"…"` **tags** tell `encoding/json` the field names. Kubernetes types use the same tags; that's how `pod.Spec.NodeName` in Go maps to `spec.nodeName` in YAML.

```go
// a (much simplified) look at how a Pod type is declared in Kubernetes:
type Pod struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`
	Spec   PodSpec   `json:"spec,omitempty"`
	Status PodStatus `json:"status,omitempty"`
}
```

## 3. Slices

```go
nodes := []string{"node-01", "node-02"}
nodes = append(nodes, "node-03")
for i, n := range nodes {
	fmt.Println(i, n)
}
first2 := nodes[:2]
fmt.Println(len(nodes), cap(nodes))
```

A slice is a **view** on an array: `len` (items now), `cap` (room before reallocating). Two slices can share the same array, so changing one can change the other: copy with `copy()` or `slices.Clone()` when you need independence.

## 4. Maps

```go
status := map[string]string{"node-01": "Ready"}
status["node-02"] = "NotReady"
if s, ok := status["node-09"]; !ok {           // the "comma ok" check
	fmt.Println("node-09 unknown")
} else {
	fmt.Println(s)
}
delete(status, "node-01")
for node, s := range status {                   // order is RANDOM on purpose
	fmt.Println(node, s)
}
```

Sort keys when output order matters: `keys := slices.Sorted(maps.Keys(status))` (Go 1.23+) or collect and `sort.Strings`.

## 5. Pointers in one paragraph

`&x` takes the address of `x`; `*p` reads through a pointer. Functions get **copies** of arguments, so to let a function change a struct, pass a pointer:

```go
func markNotReady(n *Node) { n.Ready = false }
markNotReady(&n)
```

Kubernetes code uses pointers everywhere (`*corev1.Pod`, `*int32` for optional fields like `Replicas`), so "nil pointer dereference" is the most common crash: check for `nil` before using optional fields.

## 6. JSON in and out

```go
var pods struct {
	Items []struct {
		Metadata struct{ Namespace, Name string } `json:"metadata"`
		Status   struct{ Phase string }           `json:"status"`
	} `json:"items"`
}
data, _ := os.ReadFile("/tmp/pods.json")       // GO-003 handles the error properly
if err := json.Unmarshal(data, &pods); err != nil { log.Fatal(err) }
for _, p := range pods.Items {
	if p.Status.Phase != "Running" { fmt.Println(p.Metadata.Namespace + "/" + p.Metadata.Name, p.Status.Phase) }
}
```

Only the fields you declare are decoded; the rest are ignored.

## 7. Try it yourself

**L1.** Declare `Node` and a slice of 3 nodes; print the not-Ready ones.
**L2.** Count log levels from `/tmp/app.log` (BASH-007) in a `map[string]int`; print sorted by count.
**L3.** Decode `/tmp/pods.json` (BASH-008) and list not-Running pods (section 6).
**L4.** Show the shared-array surprise: `a := []int{1,2,3}; b := a[:2]; b[0] = 9; fmt.Println(a)`.
**L5.** Write `markNotReady` with and without a pointer and compare.

## 8. Real production scenarios

**S1. An operator crashed with "nil pointer dereference" on pods still being scheduled** — optional fields like `Status.StartTime` or `Spec.Replicas` were nil. Check before use.

**S2. A report's order changed every run** — map iteration order is random; sort keys.

**S3. A JSON field was always empty** — missing or wrong `json` tag.

## 9. Interview questions

1. **Slice vs array?** Fixed size value vs a growable view (pointer, len, cap) over an array.
2. **What are struct tags for?** Metadata for encoders: JSON/YAML names, `omitempty`.
3. **Why does Kubernetes use `*int32` for `Replicas`?** To tell "not set" (nil) from 0.
4. **Is map iteration ordered?** No, deliberately random.

## Done when

- [ ] L1–L5 done; I can read a Kubernetes type definition in Go
