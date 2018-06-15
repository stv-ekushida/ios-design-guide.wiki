desc "ブランチのチケットをOPEN"
task :ticket do
  sh "open https://jira.misosiru.io/browse/`git rev-parse --abbrev-ref @ | sed -e 's/^.*\\(CORE.*\\)$/\\1/'`"
end