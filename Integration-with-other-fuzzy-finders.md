Not sure whether it's necessary to add them as builtin extensions

Add the code to `vimrc` to make those fuzzy finders works with floaterm.

- Leaderf

```vim
function! s:lf_floaterm_source(...)
  let candidates = []
  let bufs = floaterm#buflist#gather()
  for bufnr in bufs
    let bufinfo = getbufinfo(bufnr)[0]
    let name = bufinfo['name']
    let title = getbufvar(bufnr, 'term_title')
    let line = printf('    %s    %s    %s', bufnr, name, title)
    call add(candidates, line)
  endfor
  return candidates
endfunction

function! s:lf_floaterm_accept(line, arg) abort
  let bufnr = str2nr(matchstr(a:line, '\S'))
  call floaterm#terminal#open_existing(bufnr)
endfunction

function! s:lf_floaterm_preview(orig_buf_nr, orig_cursor, line, args) abort
  let bufnr = str2nr(matchstr(a:line, '\S'))
  let lnum = getbufinfo(bufnr)[0]['lnum']
  return [bufnr, lnum, '']
endfunction

let g:Lf_Extensions = get(g:, 'Lf_Extensions', {})
let g:Lf_Extensions.floaterm = {
			\ 'source': string(function('s:lf_floaterm_source'))[10:-3],
			\ 'accept': string(function('s:lf_floaterm_accept'))[10:-3],
            \ 'preview': string(function('s:lf_floaterm_preview'))[10:-3],
		\ }
```


- fzf.vim

```vim
" todo
```