# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T00:22:32.823383+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.509` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0124` n `13`; crypto_alt avg `0.0919` n `240`; crypto_major avg `0.008` n `8`; equity avg `0.0014` n `198`; fx avg `0.0046` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0075` n `21`; unknown avg `-0.1538` n `1364`
- 1h: commodity avg `0.0109` n `13`; crypto_alt avg `0.126` n `240`; crypto_major avg `0.1729` n `8`; equity avg `0.0147` n `198`; fx avg `0.0036` n `6`; index avg `-0.0032` n `27`; metal avg `0.0034` n `21`; unknown avg `2.1957` n `1334`
- 4h: commodity avg `0.0169` n `13`; crypto_alt avg `1.3087` n `240`; crypto_major avg `1.5434` n `8`; equity avg `0.3567` n `198`; fx avg `0.0031` n `6`; index avg `0.0144` n `27`; metal avg `0.0344` n `21`; unknown avg `0.2164` n `1182`
- 24h: commodity avg `-0.52` n `13`; crypto_alt avg `2.2589` n `240`; crypto_major avg `2.5152` n `8`; equity avg `0.5199` n `197`; fx avg `0.1095` n `6`; index avg `-0.0289` n `27`; metal avg `0.3099` n `21`; unknown avg `0.498` n `1089`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1321`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
