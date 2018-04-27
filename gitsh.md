function gitCommond() {
	echo "excute git commond\n"
	git fetch
	# git checkout develop
	git pull --rebase
	# git checkout master
	# git pull --rebase
	# git checkout feature/new_player
	# git branch -d release/v1.0.0
}

function doCommond() {
	echo "cd $1 \n"
	cd $1
	gitCommond
	cd ../
}

function gitBatch() {
	echo "======= gitBatch ======"
	for file in `ls`
	do
		if test -d "${file}/.git"
		then
			echo "$file"
			doCommond $file
		fi
	done
}

echo "=========== Begin ==========="

gitCommond

gitBatch

echo "=========== End =========="
