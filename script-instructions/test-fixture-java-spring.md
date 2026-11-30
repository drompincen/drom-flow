# Java test fixture

The Java corpus the repo-intel extractor is tested on. Data, not tools: `tests/repo-intel/fixtures/java-spring.ground-truth.json` depends on it byte for byte.

Each `## <path>` section below is one source file; a heading naming several paths writes the same
file to each. `java scripts/GenerateScripts.java` (or the awk command in `start-here.md`) writes it
there, relative to the repository root, with LF line endings; the generated file is gitignored.

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/api/CaseController.java

````java
package com.acme.api;

import com.acme.model.Case;
import com.acme.service.CaseService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/cases")
public class CaseController {

    private final CaseService caseService;

    public CaseController(CaseService caseService) {
        this.caseService = caseService;
    }

    @GetMapping("/{id}")
    public Case getById(Long id) {
        return caseService.getCase(id);
    }

    @PostMapping("/")
    public Case create(String title) {
        return caseService.createCase(title);
    }

    @PutMapping("/{id}")
    public Case update(Long id, String title) {
        return caseService.updateCase(id, title);
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/event/CaseEventListener.java

````java
package com.acme.event;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Component
public class CaseEventListener {

    @KafkaListener(topics = "case.updated")
    public void onCaseUpdated(CaseUpdatedEvent event) {
        handle(event);
    }

    private void handle(CaseUpdatedEvent event) {
        if (event != null) {
            Long id = event.caseId();
        }
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/event/CaseUpdatedEvent.java

````java
package com.acme.event;

public record CaseUpdatedEvent(Long caseId, String title) {
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/model/BaseEntity.java

````java
package com.acme.model;

public abstract class BaseEntity {
    private Long id;

    protected BaseEntity() {
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/model/Case.java

````java
package com.acme.model;

public class Case extends BaseEntity {
    private String title;
    private CaseStatus status;

    public Case() {
        this.status = CaseStatus.OPEN;
    }

    public Case(String title) {
        this.title = title;
        this.status = CaseStatus.OPEN;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public CaseStatus getStatus() {
        return status;
    }

    public void setStatus(CaseStatus status) {
        this.status = status;
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/model/CaseStatus.java

````java
package com.acme.model;

public enum CaseStatus {
    OPEN,
    IN_PROGRESS,
    CLOSED;

    public boolean isTerminal() {
        return this == CLOSED;
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/other/Helper.java

````java
package com.acme.other;

public class Helper {
    public static String help() {
        return "other-help";
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/repo/CaseAuditRepository.java

````java
package com.acme.repo;

import com.acme.model.Case;
import org.springframework.stereotype.Repository;

/**
 * Second repository declaring findById — trap for field-type resolution.
 * CaseServiceImpl only injects CaseRepository, so calls resolve only there.
 */
@Repository
public class CaseAuditRepository {

    public Case findById(Long id) {
        return null;
    }

    public void audit(Long id) {
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/repo/CaseRepository.java

````java
package com.acme.repo;

import com.acme.model.Case;
import org.springframework.stereotype.Repository;

@Repository
public class CaseRepository {

    public Case findById(Long id) {
        return null;
    }

    /** Same simple name as java.util.List.get — field-type must disambiguate. */
    public Case get(Long id) {
        return findById(id);
    }

    public Case save(Case entity) {
        return entity;
    }

    public void delete(Long id) {
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/service/CaseService.java

````java
package com.acme.service;

import com.acme.model.Case;

public interface CaseService {
    Case getCase(Long id);

    Case createCase(String title);

    Case updateCase(Long id, String title);
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/service/CaseServiceImpl.java

````java
package com.acme.service;

import com.acme.model.*;
import com.acme.repo.CaseRepository;
// import com.acme.other.Helper;
import com.acme.util.Helper;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;

@Service
public class CaseServiceImpl implements CaseService {

    private final CaseRepository caseRepository;

    public CaseServiceImpl(CaseRepository caseRepository) {
        this.caseRepository = caseRepository;
    }

    @Override
    public Case getCase(Long id) {
        // Resolves to CaseRepository.findById via declared field type — not CaseAuditRepository
        Case found = caseRepository.findById(id);
        String hint = Helper.help();
        // Helper.help() from other package — commented out, must not appear in graph
        // com.acme.other.Helper.help();
        List<Case> buffer = new ArrayList<>();
        if (found != null) {
            buffer.add(found);
            // Local List.get — must NOT resolve to any repository method named get
            Case first = buffer.get(0);
            first.setTitle(Helper.format(hint));
        }
        String decoy = "import com.acme.other.Helper; Helper.help();";
        return found;
    }

    @Override
    public Case createCase(String title) {
        Case entity = new Case(title);
        entity.setStatus(CaseStatus.OPEN);
        return caseRepository.save(entity);
    }

    @Override
    public Case updateCase(Long id, String title) {
        Case entity = caseRepository.findById(id);
        if (entity != null) {
            entity.setTitle(title);
            entity.setStatus(CaseStatus.IN_PROGRESS);
            return caseRepository.save(entity);
        }
        return null;
    }

    private void touch(Case entity) {
        if (entity != null && entity.getStatus() == CaseStatus.CLOSED) {
            caseRepository.delete(entity.getId());
        }
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/main/java/com/acme/util/Helper.java

````java
package com.acme.util;

public class Helper {
    public static final String VERSION = "1.0";

    private Helper() {
    }

    public static String help() {
        return "util-help";
    }

    public static String format(String value) {
        return VERSION + ":" + value;
    }
}
````

## tests/repo-intel/fixtures/java-spring/src/test/java/com/acme/service/CaseServiceImplTest.java

````java
package com.acme.service;

import com.acme.model.Case;
import com.acme.repo.CaseRepository;
import org.junit.jupiter.api.Test;

public class CaseServiceImplTest {

    @Test
    public void testGetCase() {
        CaseRepository repo = new CaseRepository();
        CaseServiceImpl service = new CaseServiceImpl(repo);
        Case result = service.getCase(1L);
    }

    @Test
    public void testCreateCase() {
        CaseRepository repo = new CaseRepository();
        CaseServiceImpl service = new CaseServiceImpl(repo);
        Case created = service.createCase("demo");
    }
}
````
