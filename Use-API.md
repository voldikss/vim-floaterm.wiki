There are some functions that you can use as APIs. 

**Note: might have some breaking changes**

### API list

- `floaterm#new(bang, cmd, winopts, jobopts)`
- `floaterm#terminal#send(bufnr, cmds)`

### Use cases

- Use `yarn watch build` in floaterm

  ```vim
  command! YarnWatch call floaterm#new(0, 'yarn watch', {}, {
    \ 'on_stdout': function('WatchCallback'),
    \ 'on_stderr': function('WatchCallback'),
    \ 'on_exit': function('WatchCallback'),
    \ })
  function! WatchCallback(job, data, event) abort
    if a:event == 'stdout'
      if match(a:data, '\CERROR') > -1
        let g:watch_status = 'yarn watch error'
      else
        let g:watch_status = 'yarn watching'
      endif
    elseif a:event == 'stderr'
      let g:watch_status = ''
    else
      let g:watch_status = 'yarn watch failed'
    endif
  endfunction
  ```

  Then you have floaterm running `yarn watch` in the background. By adding `g:watch_status` to your statusline, you can see the build status without opening the floaterm.

  ![](https://user-images.githubusercontent.com/20282795/84460614-fc8a0200-ac9c-11ea-9713-d6f131552967.gif)

