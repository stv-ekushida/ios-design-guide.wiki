desc "ブランチのチケットをOPEN"
task :ticket do
  sh "open https://jira.misosiru.io/browse/`git rev-parse --abbrev-ref @ | sed -e 's/^.*\\(CORE.*\\)$/\\1/'`"
end

desc "マージ済みBranchお掃除"
task :cleanup do
  sh "git branch --merged | grep -vE '^\\*|master$|develop$' | xargs -I % git branch -d %"
end