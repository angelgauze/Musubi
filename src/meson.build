musubi_sources = [
  'main.vala',
  'application.vala',
  'window.vala',
]

# Set config data
conf = configuration_data()
conf.set_quoted('APP_ID', app_id)
conf.set_quoted('G_LOG_DOMAIN', 'Musubi')
conf.set_quoted('PACKAGE_VERSION', meson.project_version())
conf.set_quoted('GETTEXT_PACKAGE', meson.project_name())
conf.set_quoted('DATADIR', get_option('prefix') / get_option('datadir'))
conf.set_quoted('LOCALEDIR', get_option('prefix') / get_option('localedir'))
configure_file(output: 'config.h', configuration: conf)

# Include the BUILD directory where config.h is generated
config_inc = include_directories('.')

add_project_arguments(
  '-include', 'config.h',
  '-DGETTEXT_PACKAGE="@0@"'.format(meson.project_name()),
  language: 'c',
)

# For Vala: generate a Config.vala with constants
config_vala = configure_file(
  input: 'Config.vala.in',
  output: 'Config.vala',
  configuration: conf,
)
musubi_sources += config_vala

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
  include_directories: config_inc,
  install: true,
)