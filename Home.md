Welcome to the alive-nj wiki!

Alive-NJ-2.1 includes several encoding variants for Alive, which may be selected using the `--encoding` command-line option. When no encoding is specified, Alive-NJ uses `smtundef`.

Several options are described by the [LLVM Language Reference](http://llvm.org/docs/LangRef.html) as having “undefined results”. We normally interpret this as an arbitrary bit-pattern, similar to LLVM's `undef` constant, but a poison value is also a reasonable interpretation. Operations which return undefined results include:

- shifts, when the shift amount equals or exceeds the argument bit-width
- floating-point operations including a `nnan` (or `ninf`) attribute, where one of the arguments is `NaN` (or infinite)
- floating-point conversions, where the input value is outside the range of the target type

The encoding `pldi2015` reflects the semantics of Alive described in the original paper from PLDI 2015. Since then, we have come to [consider these semantics incorrect](https://compilersatrutgers.wordpress.com/2017/05/24/llvms-shifty-semantics/).

The encoding `poisononly` is our interpretation of the semantics proposed by Lee, et. al., in [“Taming Undefined Behavior in LLVM”](http://www.cs.utah.edu/~regehr/papers/undef-pldi17.pdf) (PLDI 2017). This effectively replaces `undef` with `poison` and adds the `freeze` instruction.

<table>
<tr>
<th>Encoding</th>
<th>Undefined results</th>
<th><code>select poison, %x, %y</code></th>
<th><code>select True, %x, poison</code></th>
<th>Other</th>
</tr>

<tr>
<th>pldi2015</th>
<td><code>undef</code></td>
<td><code>poison</code></td>
<td><code>poison</code></td>
<td>Too-large shifts are undefined behavior. Division by poison is poison. Inputs are never poison.</td>
</tr>

<tr>
<th>smtundef</th>
<td><code>undef</code></td>
<td><code>poison</code></td>
<td><code>poison</code></td>
<td></td>
</tr>

<tr>
<th>cpselect</th>
<td><code>undef</code></td>
<td><code>poison</code></td>
<td><code>%x</code></td>
<td></td>
</tr>


<tr>
<th>nccpselect</th>
<td><code>undef</code></td>
<td><code>select undef, %x, %y</code></td>
<td><code>%x</code></td>
<td></td>
</tr>

<tr>
<th>ubselect</th>
<td><code>undef</code></td>
<td>Undefined behavior</td>
<td><code>poison</code></td>
<td></td>
</tr>

<tr>
<th>ubcpselect</th>
<td><code>undef</code></td>
<td>Undefined behavior</td>
<td><code>%x</code></td>
<td></td>
</tr>


<tr>
<th>smtpoison</th>
<td><code>poison</code></td>
<td><code>poison</code></td>
<td><code>poison</code></td>
<td></td>
</tr>


<tr>
<th>poisononly</th>
<td><code>poison</code></td>
<td><code>poison</code></td>
<td><code>%x</code></td>
<td>Support for <code>freeze</code>.</td>
</tr>

</table>