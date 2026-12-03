project('disc_type', 'c')
cc = meson.get_compiler('c')

libdvdread_dep = dependency('dvdread')
libbluray_dep = dependency('libbluray')

executable('disc_type', 'disc_type.c', dependencies: [ libdvdread_dep, libbluray_dep ], install: true)
