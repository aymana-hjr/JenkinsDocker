node{
  def app
    stage('Clone') {
      checkout scm
    }
    
    stage('Build image') {
      app = docker.build("xavki/nginx")
    }

  stage('Run image') {
        docker.image('xavki/nginx').withRun('-p 80:80') { c ->

            sh 'docker ps'

            def ip = sh(
                script: "docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ${c.id}",
                returnStdout: true
            ).trim()

            sh 'sleep 2'
            sh "curl http://${ip}:80"
        }
    }
}
