At this moment we have only this JPA entity model to persist on H2 database memory. Here is the definition of this POJO, and lets explain each of the annotations used here.

> ## JPA Annotations

* @Entity
* @Table
* @Id
* @Column
* @Temporal

> ## Springframework Annotations

* @DateTimeFormat

> ## Lombok Annotations

* **@NoArgsConstructor**: Will generate a constructor with no parameters. If this is not possible (because of final fields), a compiler error will result instead.

* **@AllArgsConstructor**: Generates a constructor with one parameter for each field in your class. Fields marked with @NonNull result in null checks on those parameters.

* **@Builder**: This annotation produces complex builder APIs for our class.

* **@Data**: A convenient shortcut annotation that bundles the features of @ToString, @EqualsAndHashCode, @Getter / @Setter and @RequiredArgsConstructor together.

> ## Document
```
@Entity
@Table(name = "documents")
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Data
public class Document {

    @Id
    @Column(name = "code")
    private String code;

    @Column(name = "source")
    private String source;

    @Column(name = "code_list_code")
    private String codeListCode;

    @Column(name = "display_value")
    private String displayValue;

    @Column(name = "long_description")
    private String longDescription;

    @Column(name = "from_date")
    @DateTimeFormat(pattern = "dd-MM-yyyy")
    @Temporal(TemporalType.DATE)
    private Date fromDate;

    @Column(name = "to_date")
    @DateTimeFormat(pattern = "dd-MM-yyyy")
    @Temporal(TemporalType.DATE)
    private Date toDate;

    @Column(name = "sorting_priority")
    private Integer sortingPriority;
}
```
