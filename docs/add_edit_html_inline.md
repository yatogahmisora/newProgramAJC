# Guide: inline add/edit in an item table

How to replace a separate "Add Item / Edit Item" form under an item table with inputs inside the table itself.

- **Add:** the Tambah button sits above the table and opens an input row at the bottom.
- **Edit:** ✎ turns that item's own row into inputs.
- **Keys:** Enter or ✓ saves. Esc or ✕ cancels.
- Only one input row is open at a time.

```
                                                                  [ TAMBAH ]
KODE BARANG     NAMA BARANG      QTY         SAT      ACTIONS
BRG001          Kabel NYM        1,250.00    PCS      [✎][🗑]
[BRG002    ]    [Saklar     ]    [   5.00]   [BOX▾]   [✓][✕]    <- edit: the item's own <tr>
[       🔍]     [           ]    [   0.00]   [   ▾]   [✓][✕]    <- add: a <tr> in <tfoot>
```

(The two input rows are drawn together only to show both. They are never open at the same time.)

## How to use this guide in a session

Paste something like:

> Follow docs/add_edit_html_inline.md and apply it to `#<table id>` in `resources/views/<domain>/<page>.blade.php`. Ask me the questions in section 1 first.

## Reference pages

All in `resources/views/gudang/`. Copy from the page closest to the one you are changing.

| Page | Prefix | Use it as the example for |
|---|---|---|
| `koreksistock` | `ks` | The most complete version: 🔍 picker, linked fields (Debet locks Kredit), live Total, Tambah row reopens after saving |
| `permintaanpemakaian` | `pp` | Kode + Qty + Satuan, with the autoNumeric plugin on Qty |
| `permintaantransferbarang` | `prt` | Satuan saved as a number (1/2/3) |
| `gudangreturpenyerahansample` | `rsp` | Picking a document line that fills several fields; hidden inputs inside the row |
| `pembebanansample` | `bbs` | A dropdown filled once at page load; a hidden `urut` input that delete also uses |
| `gudangpenyerahankonsinyasi`, `pemakaianbarang` | `pkk`, `pbk` | Edit only, and only Qty changes: replace two cells, not the whole row |

## 1. Read first, then ask

Read before changing anything:

- The table and the add/edit form markup.
- The functions that open add, open edit, save add, save edit, cancel, delete, and redraw the table.
- Every place that hides the old form (usually `$(".showhide").hide()` or `$(".showhideitem").hide()`).
- The page's own number helpers. The same name behaves differently on different pages (see section 6).
- The controller's save and detail methods, for what each field means.

Ask the user about anything the page doesn't settle. Usual questions:

1. After saving a new item, does the Tambah row stay open for the next one, or close?
2. Which fields can be changed in edit? (Kode is normally locked.)
3. Do the inputs use the same number format as the saved rows?
4. Should the 🔍 picker get the `rt-picker-v2` look at the same time?
5. If a form field has no matching column: add a column, or put it inside an existing cell?

## 2. Markup

Delete the old form. Move the button above the table and add an empty `<tfoot>`:

```html
<div class="row">
    <div class="col-md-12 text-right">
        <button id="buttonAddItem" type="button" class="btn btn-chip-biru" onclick="buttonAddItem()">Tambah</button>
    </div>
</div>

<div class="container-fluid mt-4" style="padding: 0">
    <div class="dph-table-outer">
        <div class="dph-table-wrap">
            <table id="addTable" class="dph-tb">
                <thead>
                    <tr>
                        <th scope="col">Kode Barang</th>
                        <th scope="col">Nama Barang</th>
                        <th scope="col">Qty</th>
                        <th scope="col">Sat</th>
                        <th scope="col">Actions</th>
                    </tr>
                </thead>
                <tbody id="addTableData"></tbody>
                <tfoot id="addTableFoot"></tfoot>
            </table>
        </div>
    </div>
</div>
```

- Use one plain header row: no `bg-primary`, no inline padding.
- Keep the button's existing `id` and `onclick`. Other code may hide it in Detail mode.
- No new CSS is needed. `.dph-tb`, `.dph-inline-row`, `.dph-inline-inp` and `.dph-inline-num` are in `public/css/tableMaster2.css`, which the `newmasterTest` layout loads. On a page with another layout, check that it is loaded.
- Don't set a height on the 🔍 button. Put it in the same `.input-group` as its input, inside the `tr.dph-inline-row`, and the shared CSS stretches it to the input's height. Inputs are 38px tall inside `#formBsGrid` and 30px outside it, so a fixed button height is wrong on one or the other.

**Why `<tfoot>`:** redrawing the items replaces the whole `<tbody>`. A Tambah row in there would be wiped; `<tfoot>` is left alone.

## 3. JavaScript

Choose a short prefix that the page doesn't use yet (`xx` below).

**Keep the old input IDs.** The save functions read fields by ID, so they keep working with little or no change.

```js
var xxInlineEditIndex = -1; // index of the row being edited, -1 = none

// The only place that builds item rows.
function xxRenderItemRows() {
    xxInlineEditIndex = -1;
    let html = "";
    listData.forEach((item, i) => {
        html += `<tr>
            <td>${item.kodebrg}</td>
            <td>${item.namaBrg}</td>
            <td class="text-right">${formatAngkaX(item.Qnt)}</td>
            <td class="text-center">${item.Satuan}</td>
            <td class="text-center"><div class="action-buttons">
              <button class="btn-action-sm btn-action-success" type="button" onclick="buttonEditItem(${i})"><i class="bi bi-pen"></i></button>
              <button class="btn-action-sm btn-action-danger" type="button" onclick="buttonDeleteItem(${i})"><i class="bi bi-trash"></i></button>
            </div></td>
          </tr>`;
    });
    // colspan = the real number of columns
    if (!listData.length) html = `<tr><td colspan="5" class="text-center">Belum ada data</td></tr>`;
    document.getElementById("addTableData").innerHTML = html;
}

// mode: "add" | "edit". Returns the <td>s only.
function xxInlineRowHtml(mode) {
    const edit = mode === "edit";
    const kode = edit
        ? `<input id="AddAddKodeBrg" type="text" class="form-control form-control-sm dph-inline-inp" aria-label="Kode Barang" disabled>`
        : `<div class="input-group input-group-sm flex-nowrap">
             <input id="AddAddKodeBrg" type="text" class="form-control dph-inline-inp" placeholder="Kode Barang" autocomplete="off" aria-label="Kode Barang"
                    onkeypress="onKeyPressBarang(event)" onkeydown="xxInlineKey(event, 'add', true)">
             <button id="buttonAddListBarang" type="button" onclick="buttonAddListBarang()" class="btn btn-chip-biru" title="Cari Barang"><i class="bi bi-search"></i></button>
           </div>`;
    return `
        <td>${kode}</td>
        <td><input id="AddAddNamaBrg" type="text" class="form-control form-control-sm dph-inline-inp" aria-label="Nama Barang" disabled></td>
        <td><input id="AddAddQnt" type="text" inputmode="decimal" value="0.00" class="form-control form-control-sm dph-inline-inp dph-inline-num text-right" aria-label="Qty"
                   oninput="formatAngkaInput(event)" onkeydown="xxInlineKey(event, '${mode}')"></td>
        <td><select id="AddAddSatuan" class="form-control form-control-sm dph-inline-inp" aria-label="Satuan" onkeydown="xxInlineKey(event, '${mode}')"></select></td>
        <td class="text-center"><div class="action-buttons">
          <button type="button" class="btn-action-sm btn-action-success" title="Simpan" onclick="${edit ? "submitEditItem()" : "submitAddItem()"}"><i class="bi bi-check2"></i></button>
          <button type="button" class="btn-action-sm btn-action-danger" title="Batal" onclick="xxInlineTutup()"><i class="bi bi-x"></i></button>
        </div></td>`;
}

// Closes whichever input row is open.
function xxInlineTutup() {
    document.getElementById("addTableFoot").innerHTML = "";
    if (xxInlineEditIndex >= 0) xxRenderItemRows();
}

function xxInlineFokus(id) {
    const el = document.getElementById(id);
    if (!el) return;
    el.scrollIntoView({ block: "nearest" });
    el.focus();
    if (el.select) el.select();
}

// escOnly: for Kode Barang, where Enter searches instead of saving.
function xxInlineKey(e, mode, escOnly = false) {
    if (e.key === "Enter" && !escOnly) {
        e.preventDefault(); // so this Enter can't reach the next focused input
        if (e.repeat) return;
        if (mode === "edit") submitEditItem();
        else submitAddItem();
    } else if (e.key === "Escape") {
        e.preventDefault();
        e.stopPropagation();
        xxInlineTutup();
    }
}
```

Opening the rows:

```js
function buttonAddItem() {
    // keep the page's existing checks here (gudang chosen, access, ...)
    xxInlineTutup();
    barangx = {}; // forget the previously picked item
    document.getElementById("addTableFoot").innerHTML =
        `<tr class="dph-inline-row">${xxInlineRowHtml("add")}</tr>`;
    xxInlineFokus("AddAddKodeBrg");
}

function buttonEditItem(index) {
    xxInlineTutup();
    // Find the <tr> AFTER closing: the tbody may just have been redrawn.
    const tr = document.querySelectorAll("#addTableData > tr")[index];
    if (!tr || !listData[index]) return;
    itemEdit = listData[index];

    tr.classList.add("dph-inline-row");
    tr.innerHTML = xxInlineRowHtml("edit");
    xxInlineEditIndex = index;

    // Set values with .value, not inside the template: names can contain quotes.
    document.getElementById("AddAddKodeBrg").value = itemEdit.kodebrg;
    document.getElementById("AddAddNamaBrg").value = itemEdit.namaBrg;
    document.getElementById("AddAddQnt").value = formatAngkaDisplay(itemEdit.Qnt);
    // Fill #AddAddSatuan's options, then select the saved one.
    xxInlineFokus("AddAddQnt");
}
```

**If only Qty can be edited**, replace just the Qty and Actions cells (`tr.cells[n].innerHTML = ...`) and leave the others as text. See `buttonKoreksiEdit()` in `pemakaianbarang`.

## 4. Connect it to the existing code

- [ ] Redraw functions call `xxRenderItemRows()` instead of building rows themselves.
- [ ] Every hide of the old form becomes `xxInlineTutup()`. If the same class also hides another panel, keep the hide and add the call.
- [ ] Opening another document, starting a new one and closing the form all call `xxInlineTutup()`, **before** `listData` is emptied.
- [ ] To keep adding: after a successful add and refresh, call `buttonAddItem()` again. Do this only on success, so a rejected save keeps what the user typed.
- [ ] Code that touches removed elements is deleted or null-checked: labels, the two Simpan buttons, and the 🔍 button, which doesn't exist in edit mode.
- [ ] Hidden inputs the save functions read still exist, inside the row or beside the table. If **delete** reads one, it must be outside the row.
- [ ] Detail mode still hides the Tambah button and the Actions column, if it did before.

## 5. The 🔍 picker (optional)

- Give the modal the class `rt-picker-v2`, and its dialog `modal-dialog modal-xl modal-dialog-centered`. Use a plain `<thead>`.
- Remove the `picker-kas` class script and any page CSS with `!important` on that table's header.
- Use `dom: 'lfr<"rt-picker-scroll"t><"rt-picker-bawah"ip>'` so the pager stays below the scrolling rows.
- Build the DataTable once the modal is visible (`shown.bs.modal`), otherwise columns are measured at 0px. If it must be built earlier, set `autoWidth: false` and call `columns.adjust()` on `shown.bs.modal`.
- Bind `shown.bs.modal` once at page load, not each time the picker opens.
- After a pick, move focus to Qty on `hidden.bs.modal`.

Full example: `ksInitBarangTable()`, `ksOpenBarangPicker()` and `buttonAddPickBarang()` in `koreksistock`.

While there, look at the controller's search query. If the text is pasted into the SQL (`like '%".$req->search."%'`), tell the user and offer to bind it. Use a different placeholder name for each use, because the SQL Server connection can't repeat one:

```php
$search = '%' . $req->search . '%';
// ... a.namabrg like :searchNama or a.kodebrg like :searchKode
["searchNama" => $search, "searchKode" => $search]
```

## 6. Mistakes to avoid

| Mistake | Result | Do this |
|---|---|---|
| Changing the input number format but not the function that parses it | `10.00` is saved as `1000` | Change the display, typing and parsing helpers together, then test them |
| `parseFloat("1,250.00")` | Saves `1` | Remove the commas first, or keep that input `type="number"` |
| Assuming what `formatAngkaInput` takes | Error while typing | Check the page: some versions take the event, others the element |
| Delete writes to the global `itemEdit` | Cancel a delete while editing another row, and ✓ then saves to the wrong item | Use a local variable in delete |
| Not clearing the picked item (`barangx`) | The next item passes checks using the previous item's stock | Reset it when the Tambah row opens |
| Plugins or `$("#id").on(...)` set up at page load | Nothing happens: the input didn't exist yet | Use inline handlers or `$(document).on("keypress", "#id", ...)`, and start plugins when the row opens |
| Locking a linked field only on blur | Tab lands on a field that is just being disabled | Lock it in `oninput` too |
| Blur code without null checks | Error when the row is removed while focused | Return early if the element is missing |
| Edit fills Qty with the converted base quantity | `2 BOX` becomes `24 PCS` on an unchanged save | Fill the quantity and unit the user originally entered |
| Giving the 🔍 button a fixed height, or leaving out `.input-group` / `dph-inline-row` | The button is shorter than its input | Let the shared CSS stretch it (section 2) |
| Header order differs from the row order | Sat and Qty appear swapped | Compare `<th>` and `<td>` order in the add, edit and detail tables |

## 7. Check before finishing

1. The Blade file compiles, and the compiled PHP passes `php -l`.
2. The inline JavaScript passes `node --check` (with the Blade tags replaced by dummy values).
3. The number of `<div>` minus `</div>` is the same as before the change.
4. Searching for the removed IDs, classes and functions finds nothing.
5. Number helpers: `10.00` gives 10, `1,250.00` gives 1250, and formatting then parsing 1250.5 gives 1250.5.
6. Don't test by calling the save or delete endpoints: the `SML` connection is the real business database.

Then ask the user to try these in the browser:

- Open the Tambah row: the 🔍 button is as tall as the Kode input.
- Add an item with 🔍, and another by typing its kode and pressing Enter.
- Save with Enter; cancel with Esc.
- Edit an item and save it unchanged: nothing should change.
- Open an edit, then click Tambah, or ✎ on another row: the first row should close.
- Start editing one row, click 🗑 on another and cancel, then save the edit.
- Delete the last item.
- Open Detail: no Tambah button and no input row.

Finish by listing every file that was changed.
