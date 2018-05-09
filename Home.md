vi /opt/tomcat/bin/setenv.sh

export JAVA_HOME="/usr/lib/jvm/java-8-oracle"
export JRE_HOME="/usr/lib/jvm/java-8-oracle/jre"
export CATALINA_HOME="/opt/tomcat"
export JAVA_OPTS="-server -Djava.awt.headless=true -Xms384M -Xmx512M -XX:MaxPermSize=256M"

# export CATALINA_OPTS="$CATALINA_OPTS -XX:SoftRefLRUPolicyMSPerMB=36000"
# export CATALINA_OPTS="$CATALINA_OPTS -XX:+UseParallelGC"
# export CATALINA_OPTS="$CATALINA_OPTS --XX:+UseParNewGC"