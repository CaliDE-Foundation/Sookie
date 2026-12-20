install_man('sookie.1')

rst2man = find_program('rst2man', 'rst2man.py')

custom_target('gdctl.1',
  input: 'gdctl.rst',
  output: 'gdctl.1',
  command: [rst2man, '--syntax-highlight=none', '@INPUT@'],
  capture: true,
  install_dir: mandir + '/man1',
  install: get_option('shared_mutter_files')
)

custom_target('gnome-service-client.1',
  input: 'gnome-service-client.rst',
  output: 'gnome-service-client.1',
  command: [rst2man, '--syntax-highlight=none', '@INPUT@'],
  capture: true,
  install_dir: mandir + '/man1',
  install: get_option('shared_mutter_files')
)
