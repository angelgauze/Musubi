musubi_sources = [
  'main.vala',
  'application.vala',
  'window.vala',
]

# For Vala: generate a Config.vala with constants
config_vala = configure_file(
  input: 'Config.vala.in',
  output: 'Config.vala',
  configuration: conf,
)
musubi_sources += config_vala

# For C: define GETTEXT_PACKAGE for gi18n-lib.h
add_project_arguments(
  '-DGETTEXT_PACKAGE="@0@"'.format(meson.project_name()),
  language: 'c',
)

# Project deps
musubi_deps = [
  dependency('gtk4'),
  dependency('libadwaita-1', version: '>= 1.4'),
]

# Add compiled gresources
musubi_sources += gnome.compile_resources('musubi-resources', 'musubi.gresource.xml', c_name: 'musubi')

executable(
  'musubi',
  musubi_sources,
  dependencies: musubi_deps,
  install: true,
)
