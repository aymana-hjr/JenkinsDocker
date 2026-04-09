node {
    def registryProjet = 'registry.gitlab.com/aymanehajry4/jenkins'
    def IMAGE = "${registryProjet}:version-${env.BUILD_ID}"
    def img

    stage('Clone') {
        git branch: 'master',
            url: 'https://github.com/aymana-hjr/JenkinsDocker.git'
    }

    stage('Build') {
        img = docker.build("${IMAGE}", '.')
    }

    stage('Run') {
        img.withRun("--name run-${env.BUILD_ID} -p 80:80") { c ->

            def ip = sh(
                script: "docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ${c.id}",
                returnStdout: true
            ).trim()

            sh 'sleep 2'
            sh "curl http://${ip}:80"
        }
    }

    stage('Push') {
        docker.withRegistry('https://registry.gitlab.com', 'gitlab-registry') {
            img.push('latest')
            img.push("version-${env.BUILD_ID}")
        }
    }
}
