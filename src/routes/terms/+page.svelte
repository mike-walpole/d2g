<script>
	import { Button, Header, HeaderNav, HeaderNavItem } from 'carbon-components-svelte';
	import { t, currentLanguage, switchLanguage } from '$lib/stores/config.js';
	import { goto } from '$app/navigation';

	// Enhanced language switching with override tracking
	function handleLanguageSwitch(lang) {
		console.log('🔄 User manually switched to language:', lang);
		switchLanguage(lang);
		// Mark that user has manually chosen a language (override geolocation)
		localStorage.setItem('language-override', 'true');
		localStorage.setItem('preferred-language', lang);
	}
</script>

<svelte:head>
	<title>Terms of Use - Port Gdańsk Connect</title>
	<meta
		name="description"
		content="Terms of Use for Port Gdańsk Connect - Professional Cargo Transportation Services"
	/>
</svelte:head>

<Header company="Port Gdańsk Connect" platformName={t('site_tagline', 'Professional Cargo Transportation')}>
	<HeaderNav>
		<HeaderNavItem href="/" text={t('nav.home', 'Home')} />
		<HeaderNavItem onclick={() => handleLanguageSwitch('en')} text={t('EN', 'EN')} />
		<HeaderNavItem onclick={() => handleLanguageSwitch('zh')} text={t('中文', '中文')} />
	</HeaderNav>
</Header>

<!-- Hero Section -->
<section style="background: #0043ce; color: white; padding: 120px 0 64px 0; margin-top: 48px;">
	<div style="max-width: 1200px; margin: 0 auto; padding: 0 16px; text-align: center;">
		<h1 style="font-size: 48px; font-weight: normal; margin-bottom: 16px; line-height: 1.2;">
			Terms of Use
		</h1>
		<p
			style="font-size: 20px; margin-bottom: 32px; max-width: 800px; margin-left: auto; margin-right: auto;"
		>
			Please read these terms carefully before using our B2B supplier matching platform.
		</p>
		<p style="font-size: 16px; color: #b3d4fc;">
			<strong>Last Updated:</strong> January 2026
		</p>
	</div>
</section>

<!-- Content Section -->
<section class="terms-content">
	<div class="china-notice-wrapper">
		<div class="china-notice">
			<p><strong>中华人民共和国境内用户请注意：</strong> 如果您位于中华人民共和国境内，请查阅我们专门针对中国用户的使用条款。<a href="/terms/china">点击此处查看中国使用条款 →</a></p>
			<p><strong>Notice for Users in the People's Republic of China:</strong> If you are located within the PRC, please refer to our dedicated <a href="/terms/china">Terms of Use for China</a>.</p>
		</div>
	</div>
	<div class="content-wrapper">
		<div class="content-container">
			<!-- Quick Summary -->
			<div class="summary-box">
				<h2>Quick Summary - What These Terms Mean</h2>
				<p>
					These terms govern your use of our B2B supplier matching platform. By using our service,
					you agree to provide accurate business information, use the platform for legitimate
					business purposes only, and respect other users' intellectual property. We facilitate
					connections between businesses but don't guarantee results or verify all information.
					You're responsible for your own business decisions and relationships. We may suspend
					accounts that violate these terms or engage in fraudulent activity.
				</p>

				<div class="key-points">
					<h3>Key Points:</h3>
					<ul>
						<li>Use our platform for legitimate B2B matching only</li>
						<li>Provide accurate information and keep it updated</li>
						<li>Respect other users and don't spam or harass</li>
						<li>We facilitate connections but don't guarantee business outcomes</li>
						<li>You're responsible for your own business relationships and contracts</li>
						<li>
							We can suspend accounts for terms violations with proper notice and appeal rights
						</li>
					</ul>
				</div>
			</div>

			<!-- Section 1 -->
			<div class="section">
				<h2>1. Acceptance of Terms and Governing Law</h2>
				<p>
					By accessing or using Port Gdańsk Connect's B2B supplier matching platform (the "Platform"), you
					agree to be bound by these Terms of Use ("Terms"). These Terms form a legally binding
					agreement between you and Port Gdańsk Connect ("we," "us," or "our").
				</p>
				<p>
					If you're using the Platform on behalf of a business or organization, you represent that
					you have authority to bind that entity to these Terms. If you don't agree with any part of
					these Terms, you may not use our Platform.
				</p>

				<div class="legal-info">
					<h3>Governing Law and Jurisdiction</h3>
					<p>
						These Terms are governed by Polish law for EU users and Chinese law for China users. For
						users in other jurisdictions, these Terms are governed by Polish law. However, mandatory
						consumer and business protection laws in your jurisdiction will override these Terms
						where applicable and cannot be waived.
					</p>

					<h3>Updates to Terms</h3>
					<p>
						We may update these Terms from time to time to reflect legal changes or service
						improvements. We'll provide at least 30 days' advance notice of material changes through
						email and prominent platform notifications. Your continued use after the notice period
						means you accept the updated Terms. If you don't accept the changes, you may terminate
						your account before the changes take effect.
					</p>
				</div>
			</div>

			<!-- Section 2 -->
			<div class="section">
				<h2>2. Description of Service and Service Level Commitments</h2>
				<p>
					Our Platform connects businesses seeking suppliers with companies offering relevant
					products or services. We provide sophisticated matching algorithms, secure communication
					tools, and comprehensive market insights to facilitate successful B2B relationships. Our
					service includes maintaining detailed user profiles and business requirements, analyzing
					needs against our comprehensive supplier database, presenting relevant matches based on
					your specified criteria, facilitating secure initial communications between potential
					partners, and providing valuable market insights and industry trends.
				</p>

				<div class="subsection">
					<h3>Service Availability</h3>
					<p>
						We target 99.5% platform availability during business hours (9 AM to 6 PM local time)
						and 99% availability overall. Planned maintenance will be scheduled during off-peak
						hours with at least 48 hours' advance notice. We provide real-time service status
						updates.
					</p>
				</div>

				<div class="subsection">
					<h3>Role as Facilitator</h3>
					<p>
						We act strictly as a facilitator and technology provider. We don't manufacture products,
						provide services directly, participate in business transactions between users, guarantee
						the accuracy of user-provided information, or assume responsibility for business
						relationships formed through our Platform. All business relationships, contracts, and
						transactions are solely between the matched parties.
					</p>
				</div>
			</div>

			<!-- Section 3 -->
			<div class="section">
				<h2>3. User Eligibility and Account Requirements</h2>

				<div class="subsection">
					<h3>Eligibility Requirements</h3>
					<p>
						You must be at least 18 years old and legally authorized to enter binding contracts in
						your jurisdiction. You must represent a legitimate, legally registered business entity
						or be genuinely seeking business services for commercial purposes. Personal use,
						non-commercial activities, or residential purchases are strictly prohibited.
					</p>
				</div>

				<div class="subsection">
					<h3>Account Registration and Verification</h3>
					<p>
						During registration, you must provide accurate, complete, and current information
						including valid business contact information with verifiable email and phone numbers,
						accurate company details including registration numbers and industry classification, and
						legitimate business addresses and operational locations.
					</p>
					<p>
						You're responsible for maintaining the confidentiality of your account credentials and
						monitoring all activities under your account. You must notify us immediately of any
						unauthorized access or security breaches.
					</p>
				</div>

				<div class="subsection">
					<h3>Business Verification Process</h3>
					<p>
						We implement multi-step verification procedures including validation against business
						registration databases, verification through third-party commercial data providers,
						direct contact verification with provided references, and review of submitted business
						documentation. Accounts that cannot be verified within 30 days may be suspended pending
						additional verification or permanently terminated.
					</p>
				</div>
			</div>

			<!-- Section 4 -->
			<div class="section">
				<h2>4. Acceptable Use Policy and Professional Standards</h2>

				<div class="subsection">
					<h3>Permitted Uses</h3>
					<p>
						You may use our Platform exclusively to seek suppliers or customers for legitimate
						business purposes, share accurate and up-to-date information about your business needs
						or capabilities, communicate professionally and ethically with potential business
						partners, access market insights and data relevant to your industry and business
						operations, and utilize our matching algorithms to identify suitable business
						opportunities.
					</p>
				</div>

				<div class="subsection">
					<h3>Strictly Prohibited Activities</h3>
					<p>
						The following activities will result in immediate account suspension or termination. You
						may not provide false, misleading, outdated, or deliberately incomplete business
						information, use the Platform for personal purchases, residential services, or
						non-commercial activities, send spam, harassment, or unsolicited communications to other
						users, attempt to bypass, manipulate, or reverse-engineer our matching algorithms,
						collect, harvest, or scrape user information for purposes outside the Platform, share
						account credentials or allow unauthorized third-party access, or deploy automated tools,
						bots, or scripts to access the Platform.
					</p>
					<p>
						Additionally, you may not post illegal, fraudulent, defamatory, or harmful content,
						infringe others' intellectual property rights or violate confidentiality obligations,
						attempt unauthorized access to our systems or other users' accounts, interfere with
						Platform operations or disrupt other users' experience, use the Platform to directly
						compete with our services or develop competing platforms, engage in price manipulation,
						bid rigging, or other anti-competitive practices, or violate applicable trade sanctions,
						export controls, or anti-corruption laws.
					</p>
				</div>

				<div class="subsection">
					<h3>Professional Conduct Standards</h3>
					<p>
						All Platform interactions must maintain high professional standards. Users must honor
						good faith negotiations and preliminary agreements, provide honest assessments of
						business capabilities and requirements, respect confidential information shared during
						business discussions, promptly communicate material changes in business needs,
						capabilities, or circumstances, report suspected fraudulent activity or terms violations
						immediately, and comply with all applicable industry regulations and professional
						standards.
					</p>
				</div>

				<div class="subsection">
					<h3>Consequences of Violations</h3>
					<p>
						Minor violations may result in warnings and mandatory compliance training. Serious or
						repeated violations will result in account suspension with opportunity for remediation.
						Severe violations including fraud, illegal activity, or deliberate harm to other users
						will result in immediate permanent termination with potential legal action.
					</p>
				</div>
			</div>

			<!-- Section 5 -->
			<div class="section">
				<h2>5. Content Rights and Intellectual Property Protection</h2>

				<div class="subsection">
					<h3>User Content Ownership and Licensing</h3>
					<p>
						You retain full ownership of all content you submit to the Platform including business
						descriptions, service requirements, communications, and uploaded documents. By posting
						content, you grant us a limited, worldwide, royalty-free license to use, display,
						reproduce, and distribute your content solely for the purpose of providing and improving
						Platform services.
					</p>
					<p>
						This license includes the right to process your content through our matching algorithms,
						display relevant portions to potential business partners, store content in our systems
						and backups, and analyze content patterns to improve service quality. The license
						terminates when you delete the content or permanently close your account, though we may
						retain copies as required by law or legitimate business needs.
					</p>
				</div>

				<div class="subsection">
					<h3>Content Responsibilities</h3>
					<p>
						You're solely responsible for ensuring you have proper rights to share all information
						you provide. You must not post content that violates applicable laws or regulations,
						infringes intellectual property rights of third parties, contains confidential
						information you're not authorized to disclose, includes malicious code, viruses, or
						harmful links, or violates professional obligations or industry standards.
					</p>
				</div>

				<div class="subsection">
					<h3>Our Intellectual Property Protection</h3>
					<p>
						The Platform, including its design, matching algorithms, software architecture, user
						interface, branding, and proprietary methodologies, constitutes our intellectual
						property or is licensed to us under appropriate agreements. Our matching algorithms,
						market analysis tools, and business methodologies are proprietary trade secrets
						protected by applicable intellectual property laws.
					</p>
					<p>
						You may not copy, modify, distribute, reverse engineer, or create derivative works from
						our Platform or proprietary systems. You may not use our trademarks, logos, or branding
						without explicit written permission. Violation of our intellectual property rights may
						result in immediate account termination and legal action.
					</p>
				</div>
			</div>

			<!-- Section 6 -->
			<div class="section">
				<h2>6. Platform Availability and Service Modifications</h2>

				<div class="subsection">
					<h3>Service Availability Commitments</h3>
					<p>
						We strive to maintain high Platform availability and target 99.5% uptime during standard
						business hours and 99% overall availability. We may experience occasional downtime for
						essential maintenance, security updates, or technical improvements. Planned maintenance
						will be scheduled during off-peak hours with at least 48 hours' advance notice through
						email and platform notifications.
					</p>
				</div>

				<div class="subsection">
					<h3>Unplanned Downtime</h3>
					<p>
						In cases of emergency maintenance, security incidents, or technical failures, we'll work
						to restore service as quickly as possible and provide regular status updates. We
						maintain comprehensive backup systems and disaster recovery procedures to minimize
						service disruptions.
					</p>
				</div>

				<div class="subsection">
					<h3>Platform Modifications and Feature Updates</h3>
					<p>
						We continuously improve our Platform and may modify, update, add, or discontinue
						features at any time to enhance user experience, comply with legal requirements, or
						address security concerns. We'll provide reasonable advance notice for significant
						changes that materially affect service functionality, typically 30 days for major
						feature removals or substantial workflow changes.
					</p>
				</div>
			</div>

			<!-- Section 7 -->
			<div class="section">
				<h2>7. Fees, Payment Terms, and Refund Policy</h2>

				<div class="subsection">
					<h3>Fee Structure and Billing</h3>
					<p>
						Our platform operates on a freemium model with premium features available through
						subscription. All fees are stated exclusive of applicable taxes, duties, and government
						charges. EU users will be charged VAT where applicable, and Chinese users will be
						subject to applicable Chinese taxes.
					</p>
				</div>

				<div class="subsection">
					<h3>Billing and Payment</h3>
					<p>
						Subscription fees are billed in advance on a monthly or annual basis. Payment must be
						made through approved payment methods including major credit cards and bank transfers.
						All amounts are due within 30 days of invoice date unless otherwise specified.
					</p>
				</div>

				<div class="subsection">
					<h3>Refund Policy and Service Credits</h3>
					<p>
						Subscription fees are generally non-refundable except where required by applicable
						consumer protection laws or our specific service level commitments. If we fail to meet
						our stated service availability targets, eligible users may receive service credits
						equivalent to the proportional service disruption. Refund requests must be submitted
						within 30 days of the billing period in question and will be processed within 45 days of
						approval.
					</p>
				</div>
			</div>

			<!-- Section 8 -->
			<div class="section">
				<h2>8. Enhanced Disclaimers and Liability Framework</h2>

				<div class="subsection">
					<h3>Service Disclaimers with Legal Limitations</h3>
					<p>
						We facilitate business connections but make no guarantees about match quality, business
						outcomes, partner reliability, or transaction success. We implement reasonable
						verification measures but don't independently verify all user information, business
						claims, or financial capabilities of Platform users.
					</p>
				</div>

				<div class="subsection">
					<h3>Limitation of Liability with Jurisdictional Compliance</h3>
					<p>
						To the maximum extent permitted by applicable law, our liability for any claim won't
						exceed the total fees you've paid us in the 12 months preceding the claim. We're not
						liable for indirect, incidental, consequential, or punitive damages including lost
						profits, business interruption, or data loss, except where such limitations are
						prohibited by mandatory law.
					</p>
				</div>

				<div class="subsection">
					<h3>Business Risk Allocation and User Responsibilities</h3>
					<p>
						You acknowledge that business relationships inherently carry commercial risks that are
						outside our control. You're solely responsible for conducting appropriate due diligence
						on potential partners, verifying credentials, capabilities, and business legitimacy,
						negotiating suitable contract terms and protection mechanisms, ensuring compliance with
						applicable industry regulations, and managing ongoing business relationships and dispute
						resolution.
					</p>
				</div>
			</div>

			<!-- Section 9 -->
			<div class="section">
				<h2>9. Account Suspension, Termination, and Appeal Process</h2>

				<div class="subsection">
					<h3>Termination by Users</h3>
					<p>
						You may terminate your account at any time through account settings or by contacting our
						support team. Termination doesn't relieve you of payment obligations for services
						already provided or activities conducted before termination. Upon termination, you'll
						retain access to download your business data for 90 days.
					</p>
				</div>

				<div class="subsection">
					<h3>Termination by Us with Due Process</h3>
					<p>
						We may suspend or terminate accounts following a structured process designed to ensure
						fairness and compliance with applicable law. For most violations, we'll provide written
						notice describing the specific violation and allow 15 days to address the issue before
						suspension.
					</p>
					<p>
						We may immediately suspend accounts without prior notice for suspected fraudulent
						activity, illegal content or activities, security threats to our Platform or other
						users, court orders or government directives, or activities that pose immediate risk to
						other users or our business operations.
					</p>
				</div>

				<div class="subsection">
					<h3>Appeal and Reinstatement Process</h3>
					<p>
						Suspended users may appeal decisions by submitting detailed explanations and corrective
						measures to appeals@portgdanskconnect.com. We'll review appeals within 30 days and provide
						written responses explaining our decision. Successful appeals may result in account
						reinstatement with appropriate monitoring or conditions.
					</p>
				</div>
			</div>

			<!-- Section 10 -->
			<div class="section">
				<h2>10. Enhanced Privacy and Data Protection Compliance</h2>
				<p>
					Your privacy rights are protected under our comprehensive Privacy Policy, which explains
					how we collect, use, and protect your information in compliance with GDPR, PIPL, and other
					applicable privacy laws.
				</p>

				<div class="subsection">
					<h3>Data Security Commitments</h3>
					<p>
						We implement industry-standard security measures including end-to-end encryption for
						sensitive communications, regular security audits and penetration testing, access
						controls with multi-factor authentication, employee background checks and data
						protection training, and comprehensive incident response procedures.
					</p>
				</div>
			</div>

			<!-- Section 11 -->
			<div class="section">
				<h2>11. Comprehensive Compliance and Regulatory Framework</h2>

				<div class="subsection">
					<h3>Anti-Corruption and Compliance</h3>
					<p>
						All Platform users must comply with applicable anti-corruption laws including the US
						Foreign Corrupt Practices Act (FCPA), UK Bribery Act, and equivalent laws in other
						jurisdictions. Users must not offer, pay, or accept bribes or improper payments, engage
						in facilitation payments or kickbacks, or violate local anti-corruption regulations.
					</p>
				</div>

				<div class="subsection">
					<h3>Sanctions and Export Control Compliance</h3>
					<p>
						We screen users against applicable sanctions lists including OFAC, EU sanctions lists,
						and Chinese regulatory lists. Users must comply with all applicable export control laws
						and trade sanctions. We may immediately suspend accounts that appear on sanctions lists
						or engage in prohibited trade activities.
					</p>
				</div>
			</div>

			<!-- Section 12 -->
			<div class="section">
				<h2>12. Dispute Resolution and Legal Framework</h2>

				<div class="subsection">
					<h3>Mandatory Informal Resolution</h3>
					<p>
						Before initiating formal legal proceedings, parties must attempt good faith resolution
						through our internal dispute mechanism. Submit disputes to disputes@portgdanskconnect.com with
						detailed descriptions of the issue, relevant supporting documentation, and proposed
						resolution. We'll facilitate resolution discussions and provide written responses within
						30 days.
					</p>
				</div>

				<div class="subsection">
					<h3>Formal Dispute Resolution</h3>
					<p>
						For EU Users: Disputes will be resolved through the courts of Poland or through
						EU-approved alternative dispute resolution mechanisms. EU users retain access to the
						European Commission's Online Dispute Resolution platform for cross-border disputes.
					</p>
					<p>
						For China Users: Disputes will be resolved through Chinese courts with competent
						jurisdiction or through China International Economic and Trade Arbitration Commission
						(CIETAC) arbitration if both parties agree.
					</p>
				</div>
			</div>

			<!-- Section 13 -->
			<div class="section">
				<h2>13. Contact Information and Support</h2>

				<div class="contact-info">
					<h3>General Contact Information</h3>
					<ul>
						<li><strong>General Terms Questions:</strong> legal@portgdanskconnect.com</li>
						<li><strong>Account and Service Support:</strong> support@portgdanskconnect.com</li>
						<li><strong>Privacy and Data Protection:</strong> privacy@portgdanskconnect.com</li>
						<li><strong>Intellectual Property Issues:</strong> ip-violations@portgdanskconnect.com</li>
						<li><strong>Compliance and Regulatory:</strong> compliance@portgdanskconnect.com</li>
					</ul>
				</div>

				<div class="contact-info">
					<h3>Regional Contacts</h3>
					<ul>
						<li><strong>EU Representative:</strong> eu-representative@portgdanskconnect.com</li>
						<li><strong>China Representative:</strong> china-representative@portgdanskconnect.com</li>
						<li><strong>Business Address:</strong> Gdansk, Poland</li>
					</ul>
				</div>

				<p>
					For urgent issues affecting Platform security or user safety, contact
					emergency@portgdanskconnect.com for immediate assistance.
				</p>
			</div>

			<!-- Back to Home Button -->
			<div class="back-button">
				<Button kind="primary" on:click={() => goto('/')}>← Back to Homepage</Button>
			</div>
		</div>
	</div>
</section>

<style>
	.terms-content {
		padding: 64px 0;
		background: #f4f4f4;
		min-height: calc(100vh - 200px);
	}

	.china-notice-wrapper {
		max-width: 900px;
		margin: 0 auto 24px auto;
		padding: 0 16px;
	}

	.china-notice {
		background: #fff8e1;
		padding: 20px;
		border-radius: 8px;
		border-left: 4px solid #ffc107;
	}

	.china-notice p {
		margin-bottom: 8px;
	}

	.china-notice p:last-child {
		margin-bottom: 0;
	}

	.china-notice a {
		color: #0062ff;
		text-decoration: none;
		font-weight: 500;
	}

	.china-notice a:hover {
		text-decoration: underline;
	}

	.content-wrapper {
		max-width: 900px;
		margin: 0 auto;
		padding: 0 16px;
	}

	.content-container {
		background: white;
		border-radius: 8px;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
		padding: 48px;
		line-height: 1.6;
	}

	.summary-box {
		background: #f8f9fa;
		border-left: 4px solid #0043ce;
		padding: 24px;
		margin-bottom: 32px;
		border-radius: 4px;
	}

	.summary-box h2 {
		color: #0043ce;
		margin-top: 0;
		margin-bottom: 16px;
		font-size: 24px;
	}

	.key-points {
		margin-top: 20px;
	}

	.key-points h3 {
		color: #333;
		margin-bottom: 12px;
		font-size: 18px;
	}

	.key-points ul {
		margin: 0;
		padding-left: 20px;
	}

	.key-points li {
		margin-bottom: 8px;
		color: #555;
	}

	.section {
		margin-bottom: 40px;
		padding-bottom: 32px;
		border-bottom: 1px solid #e0e0e0;
	}

	.section:last-of-type {
		border-bottom: none;
	}

	.section h2 {
		color: #0043ce;
		font-size: 28px;
		margin-bottom: 20px;
		font-weight: 600;
	}

	.subsection {
		margin-bottom: 24px;
	}

	.subsection h3 {
		color: #333;
		font-size: 20px;
		margin-bottom: 12px;
		font-weight: 600;
	}

	.section p {
		color: #555;
		margin-bottom: 16px;
		font-size: 16px;
	}

	.contact-info {
		background: #f8f9fa;
		padding: 20px;
		border-radius: 4px;
		margin: 16px 0;
	}

	.contact-info h3 {
		color: #0043ce;
		margin-top: 0;
		margin-bottom: 12px;
	}

	.contact-info ul {
		margin: 0;
		padding-left: 20px;
	}

	.contact-info li {
		margin-bottom: 8px;
		color: #555;
	}

	.legal-info {
		background: #f8f9fa;
		padding: 20px;
		border-radius: 4px;
		margin: 16px 0;
	}

	.legal-info h3 {
		color: #0043ce;
		margin-top: 0;
		margin-bottom: 12px;
	}

	.back-button {
		text-align: center;
		margin-top: 48px;
		padding-top: 32px;
		border-top: 1px solid #e0e0e0;
	}

	/* Mobile responsive adjustments */
	@media (max-width: 768px) {
		.terms-content {
			padding: 32px 0;
		}

		.content-wrapper {
			padding: 0 8px;
		}

		.content-container {
			padding: 24px 16px;
			border-radius: 4px;
		}

		.section h2 {
			font-size: 24px;
		}

		.subsection h3 {
			font-size: 18px;
		}

		.summary-box {
			padding: 16px;
		}

		.summary-box h2 {
			font-size: 20px;
		}

		.contact-info,
		.legal-info {
			padding: 16px;
		}
	}

	/* Tablet adjustments */
	@media (max-width: 1024px) and (min-width: 769px) {
		.content-container {
			padding: 36px 24px;
		}
	}

	/* Match main layout header styles */
	:global(.bx--header) {
		position: fixed !important;
		top: 0 !important;
		z-index: 1000 !important;
	}
</style>
