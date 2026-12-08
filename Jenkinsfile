
pipeline {
    agent any

    triggers {
        pollSCM('H/1 * * * *')
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                checkout scm
            }
        }

        stage('Install Apache') {
            steps {
                sh '''
                    if ! command -v apache2 >/dev/null 2>&1; then
                        sudo apt-get update
                        sudo apt-get install -y apache2
                    fi
                '''
            }
        }

        stage('Configure Apache') {
            steps {
                sh '''
                    sudo sed -i 's/^Listen 80$/Listen 8081/' /etc/apache2/ports.conf

                    sudo sed -i 's/<VirtualHost \\*:80>/<VirtualHost *:8081>/' /etc/apache2/sites-available/000-default.conf
                '''
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                    sudo cp "$WORKSPACE/index.html" /var/www/html/index.html
                    sudo chown www-data:www-data /var/www/html/index.html

                    sudo apache2ctl configtest
                    sudo systemctl enable apache2
                    sudo systemctl restart apache2
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    curl -f http://localhost:8081/
                    echo "Website deployed successfully!"
                '''
            }
        }
    }
}
