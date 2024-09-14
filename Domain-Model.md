# Iteration 1 Domain Model
![](https://github.com/NapatrSaengthongsakullert/ku-polls/blob/main/images/iteration1.jpg)

# Iteration 3 Domain Model
![](https://github.com/NapatrSaengthongsakullert/ku-polls/blob/main/images/iteration3.jpg)


```
@login_required
def vote(request, question_id):
    """process of voting"""
    question = get_object_or_404(Question, pk=question_id)
    try:
        selected_choice = question.choice_set.get(
            pk=request.POST['choice'])
    except (KeyError, Choice.DoesNotExist):
        return render(request, 'polls/detail.html', {
            'question': question,
            'error_message': "You didn't select a choice.",
        })
    else:
        try:
            vote = Vote.objects.get(
                user=request.user,
                choice__question=question)
            if vote:
                vote.choice = selected_choice
                vote.save()
        except Vote.DoesNotExist:
            new_vote = Vote.objects.create(
                user=request.user,
                choice=selected_choice)
            new_vote.save()
            messages.success(request, f'Your vote for "{selected_choice.choice_text}" has been recorded.')
            logger.info(
                f"User {request.user.username} voted on question {question.id} with choice {selected_choice.id}")
        return HttpResponseRedirect(
            reverse('polls:results', args=(question.id,)))```