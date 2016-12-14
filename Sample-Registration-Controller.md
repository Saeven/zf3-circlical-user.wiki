I've been asked a few times "What do your Registration controllers look like?".  Here's one

    class RegisterController extends AbstractActionController
    {
    
        private $userMapper;
    
        private $accessService;
    
        private $formElementManager;
    
        private $emailService;
    
        public function __construct($formElementManager, AccessService $accessService, UserMapper $userMapper, EmailService $emailService)
        {
            $this->accessService = $accessService;
            $this->formElementManager = $formElementManager;
            $this->userMapper = $userMapper;
            $this->emailService = $emailService;
        }
    
        public function indexAction()
        {
            $viewModel = new ViewModel();
            $user = $this->auth()->getIdentity();
    
            if ($user) {
                $this->redirect()->toUrl("/dashboard/");
            } else {
                $form = $this->formElementManager->get(UserForm::class, ['captcha' => true, 'country' => 'US']);
                $viewModel->setVariable('form', $form);
            }
    
            return $viewModel;
        }
    
        public function submitAction()
        {
            return $this->json()->wrap(function () {
                $request = $this->getRequest();
    
                if (!$request->isPost()) {
                    throw new \Exception("What just happened there Jimmy!");
                }
    
                $post = $this->params()->fromPost();
                $form = $this->formElementManager->get(UserForm::class, ['captcha' => true]);
                $form->setData($post);
    
                if ($form->isValid()) {
                    $user = $form->getObject();
                    $user->setTimeRegistered(new \DateTime("now"));
                    $this->userMapper->save($user);
                    $this->accessService->setUser($user);
                    $this->accessService->addRoleByName('user');
    
                    $this->auth()->create($user, $user->getEmail(), $form->get('password')->getValue());
    
                    $this->emailService->sendVerificationEmail($user);
    
                    return [
                        'success' => true,
                        'user_id' => $user->getId(),
                    ];
                } else {
                    return [
                        'success' => false,
                        'message' => "Sorry, we weren't able to make it happen. Check the form for errors.",
                        'form_errors' => $form->getMessages(),
                    ];
                }
            });
        }
    }

