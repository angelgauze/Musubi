project(
  'musubi',
  ['c', 'vala'],
  version: '0.1.0',
  meson_version: '>= 1.0.0',
  default_options: [
    'warning_level=2',
    'werror=false',
  ],
)

app_id = 'io.github.angelgauze.Musubi'
gnome = import('gnome')
valac = meson.get_compiler('vala')
srcdir = meson.project_source_root() / 'src'

# Subdirs
subdir('data')
subdir('src')

gnome.post_install(
  glib_compile_schemas: true,
  gtk_update_icon_cache: true,
  update_desktop_database: true,
)
