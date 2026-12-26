# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T05:37:29.430710+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7747` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7683` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6121` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.009` n `13`; crypto_alt avg `0.097` n `240`; crypto_major avg `0.0919` n `8`; equity avg `0.0139` n `198`; fx avg `-0.0007` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0006` n `21`; unknown avg `0.0872` n `1374`
- 1h: commodity avg `0.0171` n `13`; crypto_alt avg `0.0941` n `240`; crypto_major avg `0.1129` n `8`; equity avg `0.0317` n `198`; fx avg `0.0009` n `6`; index avg `-0.002` n `27`; metal avg `0.0017` n `21`; unknown avg `24.4547` n `1350`
- 4h: commodity avg `-0.0269` n `13`; crypto_alt avg `-0.9787` n `240`; crypto_major avg `-1.7809` n `8`; equity avg `-0.1688` n `198`; fx avg `0.0123` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0062` n `21`; unknown avg `5.1891` n `1332`
- 24h: commodity avg `0.1109` n `13`; crypto_alt avg `-0.6514` n `240`; crypto_major avg `-1.626` n `8`; equity avg `-0.3112` n `198`; fx avg `0.0175` n `6`; index avg `-0.0473` n `27`; metal avg `0.029` n `21`; unknown avg `295.0168` n `1066`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
