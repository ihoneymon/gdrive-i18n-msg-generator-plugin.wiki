시작부터 삽질이다. 일반적인 자바 프로젝트와 달리 그레이들 플러그인은 ``buildSrc/src/main/java``부터 시작한다.

[source,java]
----
package io.honeymon.gradle.i18nmsggenerator;

import org.gradle.api.Plugin;
import org.gradle.api.Project;

public class I18nMsgGeneratorPlugin implements Plugin<Project> {
    @Override
    public void apply(Project project) {
        //TODO Implementations
    }
}
----

[NOTE]
====
일반적인 자바 프로젝트 경로인 ``src/main/java``에서 플러그인 만들어봐도 ``build.gradle``에서 플러그인을 인식하지 못한다.
====

== 참고
* link:https://docs.gradle.org/current/userguide/organizing_build_logic.html#sec:build_sources[Build sources in the `buildSrc` project]