# Листинги кода TeamFinder для курсовой работы

Ниже приведены 10 фрагментов из итогового кода проекта (без изменений и выдуманных строк) с указанием файлов, номеров строк и пояснением их работы.

---

## 1. Подсчёт мест и автоматическое управление набором в команду

**Файл:** `teams/models.py` (строки 198–212)

```python
    def accepted_count(self):
        return self.applications.filter(status='accepted').count()

    def free_spots(self):
        if self.max_members is None:
            return None
        return max(self.max_members - self.accepted_count(), 0)

    def sync_recruitment_status(self):
        if self.max_members is not None:
            accepted = self.accepted_count()
            new_status = 'closed' if accepted >= self.max_members else 'open'
            if self.status != new_status:
                self.status = new_status
                self.save(update_fields=['status'])
```

**Что отвечает этот код:** Методы модели `Project` считают количество уже принятых участников (`accepted_count`) и остаток свободных мест (`free_spots`), не учитывая автора проекта. Метод `sync_recruitment_status` вызывается при изменении состава команды или лимита мест и автоматически закрывает набор (`closed`), когда лимит достигнут, либо снова открывает его (`open`), если место освободилось.

---

## 2. Защита от повторных заявок и дубликатов уведомлений

**Файл:** `teams/models.py` (строки 230–234 и 296–311)

```python
    class Meta:
        verbose_name = 'Заявка'
        verbose_name_plural = 'Заявки'
        ordering = ['-created_at']
        unique_together = ('project', 'applicant')
```

```python
def create_notification(recipient=None, message='', link='', event_key='', recipient_id=None):
    target_id = recipient.id if recipient is not None else recipient_id
    if not target_id:
        return None
    if event_key:
        existing = Notification.objects.filter(
            recipient_id=target_id, event_key=event_key
        ).first()
        if existing:
            return existing
    return Notification.objects.create(
        recipient_id=target_id,
        message=message,
        link=link,
        event_key=event_key,
    )
```

**Что отвечает этот код:** Ограничение `unique_together = ('project', 'applicant')` в модели `Application` на уровне базы данных гарантирует, что один студент не сможет подать две заявки на один и тот же проект. Функция `create_notification` перед созданием записи проверяет ключ события `event_key` у конкретного получателя, поэтому повторное срабатывание одного и того же события не создаёт дубликат уведомления.

---

## 3. Контроль доступа к командному чату и защищённое скачивание файлов

**Файл:** `teams/views.py` (строки 129–136 и 585–596)

```python
def has_chat_access(project, user):
    if not user.is_authenticated:
        return False
    if project.owner_id == user.id:
        return True
    return Application.objects.filter(
        project=project, applicant=user, status='accepted'
    ).exists()
```

```python
@login_required
def chat_attachment_download(request, pk):
    msg = get_object_or_404(ChatMessage.objects.select_related('project'), pk=pk)
    if not has_chat_access(msg.project, request.user):
        raise PermissionDenied
    if not msg.attachment:
        raise Http404
    return FileResponse(
        msg.attachment.open('rb'),
        as_attachment=True,
        filename=msg.filename(),
    )
```

**Что отвечает этот код:** Функция `has_chat_access` разрешает доступ к чату только автору проекта и участникам, чья заявка имеет статус `accepted`; при удалении участника из команды доступ прекращается мгновенно. Представление `chat_attachment_download` отдаёт загруженный файл через `FileResponse` только после проверки прав доступа, поэтому посторонние пользователи не могут скачать вложения по прямой ссылке.

---

## 4. Принятие заявки в команду с проверкой лимита и уведомлением

**Файл:** `teams/views.py` (строки 418–437)

```python
        if action == 'accept':
            if old_status == 'accepted':
                messages.info(request, 'Заявка уже была принята ранее')
                return redirect('project_detail', pk=project.pk)
            if (
                project.max_members is not None
                and project.accepted_count() >= project.max_members
            ):
                messages.error(request, 'Все места в команде уже заполнены')
                return redirect('project_detail', pk=project.pk)
            application.status = 'accepted'
            application.save(update_fields=['status'])
            project.sync_recruitment_status()
            create_notification(
                recipient=application.applicant,
                message=f'Ваша заявка на проект «{project.title}» принята!',
                link=proj_link,
                event_key=next_app_status_event_key(application, 'accepted'),
            )
            messages.success(request, 'Участник принят в команду')
```

**Что отвечает этот код:** Ветка `accept` в `application_decide` защищена от повторного принятия уже принятой заявки и проверяет, не исчерпан ли лимит участников `max_members`. После сохранения статуса `accepted` автоматически обновляется статус набора в проект, а кандидату отправляется уведомление с версионированным ключом `event_key` для нового цикла рассмотрения.

---

## 5. Создание проекта с проверкой роли, группы и отправкой на модерацию

**Файл:** `teams/views.py` (строки 294–313)

```python
@login_required
def project_create(request):
    if not can_create_project(request.user):
        raise PermissionDenied
    if request.method == 'POST':
        form = ProjectForm(request.POST)
        if form.is_valid():
            project = form.save(commit=False)
            project.owner = request.user
            project.moderation_status = 'pending'
            project.rejection_reason = ''
            project.save()
            form.save_m2m()
            project.sync_recruitment_status()
            notify_teachers_about_project(project)
            messages.success(request, 'Проект создан и отправлен на проверку преподавателю')
            return redirect('project_detail', pk=project.pk)
    else:
        form = ProjectForm()
    return render(request, 'project_form.html', {'form': form, 'title': 'Новый проект'})
```

**Что отвечает этот код:** Перед открытием формы и сохранением нового проекта `can_create_project` проверяет, что пользователь является студентом, указал курс и его учебная группа подтверждена администратором. Новый проект всегда создаётся со статусом модерации `pending` («На проверке»), а преподавателям сразу рассылаются внутренние уведомления.

---

## 6. Модерация проекта преподавателем (одобрение и отклонение с причиной)

**Файл:** `teams/views.py` (строки 493–535)

```python
        if action == 'approve':
            project.moderation_status = 'approved'
            project.rejection_reason = ''
            project.save(update_fields=['moderation_status', 'rejection_reason'])
            if old_mod != 'approved':
                cycle = (
                    Notification.objects.filter(
                        recipient=project.owner,
                        event_key__startswith=f'proj_mod:{project.pk}:',
                    ).count()
                    + 1
                )
                create_notification(
                    recipient=project.owner,
                    message=f'Ваш проект «{project.title}» одобрен преподавателем и опубликован в каталоге.',
                    link=proj_link,
                    event_key=f'proj_mod:{project.pk}:v{cycle}:approved',
                )
            messages.success(request, 'Проект одобрен и опубликован в каталоге')
```

```python
        elif action == 'reject':
            reason = request.POST.get('rejection_reason', '').strip()
            if not reason:
                messages.error(request, 'Укажите причину отклонения проекта')
                return redirect('project_detail', pk=project.pk)
            project.moderation_status = 'rejected'
            project.rejection_reason = reason
            project.save(update_fields=['moderation_status', 'rejection_reason'])
            if old_mod != 'rejected' or old_reason != reason:
                cycle = (
                    Notification.objects.filter(
                        recipient=project.owner,
                        event_key__startswith=f'proj_mod:{project.pk}:',
                    ).count()
                    + 1
                )
                create_notification(
                    recipient=project.owner,
                    message=f'Ваш проект «{project.title}» отклонён. Причина: {reason}',
                    link=proj_link,
                    event_key=f'proj_mod:{project.pk}:v{cycle}:rejected',
                )
            messages.success(request, 'Проект отклонён с комментарием для автора')
```

**Что отвечает этот код:** Преподаватель или администратор может одобрить проект — тогда он становится виден в каталоге и API, а причина отклонения очищается. При отклонении обязательно требуется непустая причина `rejection_reason`, которая сохраняется в проекте и передаётся автору в уведомлении с номером цикла проверки `v{cycle}`.

---

## 7. Фильтрация, сортировка по навыкам и пагинация каталога

**Файл:** `teams/views.py` (строки 172–194)

```python
    projects_qs = (
        Project.objects.filter(pk__in=filtered_qs.distinct().values('pk'))
        .select_related('owner', 'owner__profile', 'owner__profile__study_group')
        .prefetch_related('required_directions', 'required_skills__direction')
    )
    user_profile = get_user_profile(request.user)
    user_skill_ids = (
        set(user_profile.skills.values_list('id', flat=True))
        if user_profile is not None
        else set()
    )
    if sort == 'match' and user_skill_ids:
        projects_qs = projects_qs.annotate(
            matched_skills_db=Count(
                'required_skills',
                filter=Q(required_skills__id__in=user_skill_ids),
            )
        ).order_by('-matched_skills_db', '-created_at')
    else:
        projects_qs = projects_qs.order_by('-created_at')
    paginator = Paginator(projects_qs, PROJECTS_PER_PAGE)
    page_obj = paginator.get_page(request.GET.get('page'))
    page_projects = list(page_obj.object_list)
```

**Что отвечает этот код:** Отобранные по поисковой строке и фильтрам проекты сортируются на уровне SQL: по умолчанию по новизне (`-created_at`), а при выборе `sort=match` — по числу совпадающих со студентом навыков с помощью `Count`. Затем `Paginator` разбивает выборку по `PROJECTS_PER_PAGE` (9 проектов на страницу), загружая из базы только записи текущей страницы.

---

## 8. REST API: пагинация и подача заявки с проверками

**Файлы:** `config/settings.py` (строки 80–83) и `teams/api.py` (строки 18–30, 48–69)

```python
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10,
}
```

```python
class StandardResultsSetPagination(PageNumberPagination):
    page_size = 10
    page_size_query_param = 'page_size'
    max_page_size = 50


class ProjectListAPI(generics.ListAPIView):
    queryset = Project.objects.filter(
        status='open', moderation_status='approved'
    ).order_by('-created_at')
    serializer_class = ProjectSerializer
    permission_classes = [permissions.AllowAny]
    pagination_class = StandardResultsSetPagination
```

```python
@api_view(['POST'])
@permission_classes([permissions.IsAuthenticated])
def apply_api(request, pk):
    project = get_object_or_404(Project, pk=pk, moderation_status='approved')
    if project.owner == request.user:
        return Response({'detail': 'Нельзя подать заявку на свой проект'},
                        status=status.HTTP_403_FORBIDDEN)
    profile = get_user_profile(request.user)
    if profile is None:
        return Response({'detail': 'Заполните профиль перед подачей заявки'},
                        status=status.HTTP_403_FORBIDDEN)
    if is_teacher(request.user):
        return Response({'detail': 'Преподаватели не подают заявки в студенческие проекты'},
                        status=status.HTTP_403_FORBIDDEN)
    if not is_student_applicant(request.user):
        return Response({'detail': 'Подавать заявки могут только студенты'},
                        status=status.HTTP_403_FORBIDDEN)
    if not has_confirmed_group(request.user):
        return Response(
            {'detail': 'Для этого действия нужно, чтобы администратор подтвердил вашу учебную группу'},
            status=status.HTTP_403_FORBIDDEN,
        )
```

**Что отвечает этот код:** Настройки `REST_FRAMEWORK` и класс `StandardResultsSetPagination` включают постраничную выдачу в REST API (по 10 записей по умолчанию и до 50 через `?page_size=`) со структурой `count`, `next`, `previous`, `results`. В `apply_api` последовательно проверяются профиль, роль студента и подтверждение учебной группы, возвращая `403 Forbidden` с понятным описанием в `detail`.

---

## 9. Валидация расширений и размера вложений в чате

**Файл:** `teams/forms.py` (строки 152–164)

```python
    def clean_attachment(self):
        attachment = self.cleaned_data.get('attachment')
        if attachment:
            ext = os.path.splitext(attachment.name)[1].lower().lstrip('.')
            if ext not in ALLOWED_CHAT_EXTENSIONS:
                raise forms.ValidationError(
                    'Недопустимый формат файла. Разрешены: PDF, DOCX, XLSX, CSV, TXT, PNG, JPG, WEBP, PY, JS, TS, HTML, CSS, JSON и MD.'
                )
            if attachment.size > MAX_CHAT_ATTACHMENT_SIZE:
                raise forms.ValidationError(
                    'Размер файла превышает допустимый лимит 10 МБ.'
                )
        return attachment
```

**Что отвечает этот код:** Метод `clean_attachment` проверяет каждый загружаемый в чат файл по белому списку допустимых учебных форматов (`ALLOWED_CHAT_EXTENSIONS`) и ограничивает максимальный размер до `MAX_CHAT_ATTACHMENT_SIZE` (10 МБ). При нарушении правил форма не сохраняет сообщение и возвращает пользователю сообщение об ошибке.

---

## 10. Автоматизированный тест автозакрытия и открытия набора

**Файл:** `teams/tests.py` (строки 215–248)

```python
    def test_spots_auto_close_on_last_accept_and_reopen_on_remove(self):
        owner = make_user('team_lead', 'student', course=3)
        cand1 = make_user('cand1', 'student', course=3)
        cand2 = make_user('cand2', 'student', course=3)
        project = Project.objects.create(
            owner=owner,
            title='Командный проект',
            description='Два места',
            max_members=2,
            status='open',
            moderation_status='approved',
        )
        app1 = Application.objects.create(project=project, applicant=cand1)
        app2 = Application.objects.create(project=project, applicant=cand2)

        self.client.login(username='team_lead', password='pass12345')

        # Принятие первого участника — ещё есть место, набор открыт
        self.client.post(reverse('application_decide', args=[app1.pk, 'accept']))
        project.refresh_from_db()
        self.assertEqual(project.accepted_count(), 1)
        self.assertEqual(project.status, 'open')

        # Принятие последнего участника — места заполнены, набор закрывается автоматически
        self.client.post(reverse('application_decide', args=[app2.pk, 'accept']))
        project.refresh_from_db()
        self.assertEqual(project.accepted_count(), 2)
        self.assertEqual(project.status, 'closed')

        # Удаление участника из команды — место освобождается, набор снова открывается
        self.client.post(reverse('application_decide', args=[app2.pk, 'remove']))
        project.refresh_from_db()
        self.assertEqual(project.accepted_count(), 1)
        self.assertEqual(project.status, 'open')
```

**Что отвечает этот код:** Интеграционный тест проверяет полный цикл управления количеством мест в команде для проекта с лимитом `max_members = 2`. После принятия последнего кандидата набор автоматически переходит в статус `closed`, а после удаления участника из команды снова становится `open`.
