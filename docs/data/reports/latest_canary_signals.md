# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T00:37:48.431652+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5234` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.02` n `13`; crypto_alt avg `-0.1847` n `240`; crypto_major avg `0.0032` n `8`; equity avg `-0.0356` n `198`; fx avg `-0.0057` n `6`; index avg `-0.0057` n `27`; metal avg `-0.0102` n `21`; unknown avg `-0.0569` n `1364`
- 1h: commodity avg `-0.0183` n `13`; crypto_alt avg `-0.2481` n `240`; crypto_major avg `-0.0824` n `8`; equity avg `-0.0704` n `198`; fx avg `-0.0006` n `6`; index avg `-0.0131` n `27`; metal avg `-0.0184` n `21`; unknown avg `2.1572` n `1334`
- 4h: commodity avg `-0.0154` n `13`; crypto_alt avg `1.1441` n `240`; crypto_major avg `1.5517` n `8`; equity avg `0.3062` n `198`; fx avg `0.0066` n `6`; index avg `0.0101` n `27`; metal avg `0.0283` n `21`; unknown avg `0.2731` n `1180`
- 24h: commodity avg `-0.5217` n `13`; crypto_alt avg `2.1274` n `240`; crypto_major avg `2.5167` n `8`; equity avg `0.5189` n `197`; fx avg `0.1087` n `6`; index avg `-0.0231` n `27`; metal avg `0.3173` n `21`; unknown avg `0.3497` n `1089`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1323`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
